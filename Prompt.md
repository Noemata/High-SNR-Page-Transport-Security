# Specification: High-SNR Page Transport Security

## Role & Objective
Implement a high-assurance, point-to-point transport engine in **[TARGET LANGUAGE: Swift / Rust / C++]** for transmitting low-volume, high-value secrets (e.g., 256-bit symmetric session keys for AES-256-GCM or ChaCha20-Poly1305, credentials).

The protocol embeds each payload byte inside a 64 KB (256 × 256) page of truly random hardware noise using an out-of-band, pre-shared, single-use coordinate and mask table. This achieves information-theoretic secrecy on the wire while imposing extreme storage and processing costs on passive interceptors.

---

## 1. Hardware TRNG Recommendations & Interface
Design a pluggable `EntropySource` trait/protocol/interface so hardware backends can be swapped or mocked for testing. Target high-bandwidth True Random Number Generators (TRNGs) capable of sustaining multi-megabit to gigabit noise streams:

* **High-Throughput (Recommended):**
  * **ID Quantique Quantis PCIe-40M / PCIe-240M** (Optical QRNG, 40–240 Mbps).
  * **FPGA Ring-Oscillator / Metastability Array** (e.g., Xilinx/AMD Artix-7 or Lattice ECP5 PCIe card running parallelized entropy cells).
* **Mid-Throughput / Parallelized Arrays:**
  * **USB Array of Infinite Noise TRNGs** or **OneRNG** dongles pooled across dedicated USB root hubs.
* **Conditioning Rule:** The implementation must support reading from **at least two independent `EntropySource` instances** concurrently and XORing their raw outputs byte-for-byte to generate each 64 KB noise page. If one source degrades, the combined stream remains uniform.

---

## 2. Online TRNG Health Monitoring (NIST SP 800-90B)
Before any noise byte is used to populate a page, each raw `EntropySource` stream must pass continuous online health tests:
1. **Repetition Count Test (RCT):** Halt immediately if the same byte value repeats consecutively beyond threshold $C$.
2. **Adaptive Proportion Test (APT):** Count occurrences of the first byte in a sliding window of $W = 512$ bytes; halt immediately if the count exceeds cutoff $C$.
3. **Fail-Closed Behavior:** Any health test failure must immediately abort transmission, zeroize in-memory buffers, and raise a fatal hardware fault error.

---

## 3. Pre-Shared Insertion Table (Key Material)
Both sender and receiver share an identical, securely transported multi-terabyte binary table of truly random bytes.
* **Storage Recommendation:** Raw block device or pre-allocated file on spinning HDDs (preferred over SSDs to avoid wear-leveling interference with deterministic zeroization).
* **Entry Format (3 bytes per entry):**
  * `x: uint8` (column coordinate, 0–255)
  * `y: uint8` (row coordinate, 0–255)
  * `k: uint8` (one-time pad mask byte)
* **Strict Single-Use & Forward Secrecy:**
  * Entries are strictly single-use. Never wrap around or reuse indices.
  * Track the highest consumed `PageIndex` persistently.
  * **Zeroization:** Immediately overwrite consumed 3-byte entries (or batched 4 KB sectors upon burst completion) with zeros and flush (`fsync` / `F_FULLFSYNC`) so physical compromise of the drive cannot decrypt past traffic.

---

## 4. Payload Framing & Authentication
Before slicing a secret payload into noise pages, wrap it in a structured, authenticated frame (Big-Endian):

```text
+-------------------+---------------------+-------------------+-------------------+
| BurstID (4 bytes) | PayloadLen (2 bytes)| Payload (N bytes) | MAC (32 bytes)    |
+-------------------+---------------------+-------------------+-------------------+
```

* **MAC Key Derivation:** Consume the next 32 consecutive `k` bytes from the insertion table (advancing the table pointer by 32 entries) to form a one-time 256-bit MAC key, or use a dedicated Carter-Wegman MAC.
* **MAC Algorithm:** Compute **HMAC-SHA-256** over `BurstID || PayloadLen || Payload`.
* **Optional Resilience:** Support an optional Reed-Solomon Forward Error Correction (FEC) layer over the entire framed buffer so minor packet loss does not force a burst abort.

---

## 5. Noise Page Format & Embedding
Each byte $P_i$ of the framed (and optionally FEC-encoded) payload is transmitted in its own packet:

```text
+------------------+-------------------+--------------------+---------------------+
| Magic (2 bytes)  | BurstID (4 bytes) | PageIndex (8 bytes)| NoisePage (65536 B) |
+------------------+-------------------+--------------------+---------------------+
```

* **Cleartext Header (14 bytes, Big-Endian):**
  * `Magic`: `0x4E50` (`"NP"`)
  * `BurstID`: Matches the framed payload's `BurstID`.
  * `PageIndex`: Monotonically increasing `uint64` corresponding directly to the entry index in the insertion table (`byte_offset = PageIndex * 3`).
* **Sender Embedding Algorithm:**
  1. Fill `NoisePage[65536]` with XOR-conditioned, health-checked TRNG bytes.
  2. Read `(x, y, k)` at `table_offset = PageIndex * 3`.
  3. Compute `C = P_i ^ k`.
  4. Write `C` into `NoisePage[(y * 256) + x]`.
  5. Mark `PageIndex` for zeroization and transmit the 65,550-byte packet.

---

## 6. Receiver Logic & Security Invariants
1. **Replay & Monotonicity Guard:** Reject any packet with `PageIndex <= last_accepted_page_index`.
2. **Desync Resistance:** Seek directly to `PageIndex * 3` in the insertion table rather than assuming contiguous arrival. Handle dropped pages via FEC recovery or explicit burst timeout/abort.
3. **Extraction:** Read `(x, y, k)` at `PageIndex * 3`, extract `C = NoisePage[(y * 256) + x]`, and recover `P_i = C ^ k`. Zeroize the consumed table entry.
4. **Constant-Time Verification:** Once all pages for a `BurstID` are received, verify the 32-byte MAC in constant time.
   * **On MAC failure:** Discard the entire buffer, zeroize memory, log a tamper/corruption alert, and halt the session.
   * **On MAC success:** Output the verified payload (e.g., 256-bit symmetric key) to the caller for downstream AEAD bulk encryption.

---

## 7. Implementation Deliverables
Provide a complete, production-structured codebase containing:
1. **Core Library:**
   * `EntropySource` interface + a multi-source XOR conditioner + NIST SP 800-90B RCT/APT health monitor.
   * `TableStore` managing buffered reads, monotonic index tracking, and sector-aligned zeroization with disk sync.
   * `FrameCodec` for payload framing, HMAC-SHA-256 authentication, and constant-time verification.
   * `NoisePageTransmitter` and `NoisePageReceiver` implementing the wire format over TCP/UDP or an abstract byte stream.
2. **CLI Tool:**
   * `keygen`: Generates a test insertion table of configurable size from an entropy source.
   * `send` / `recv`: Transmits and receives a secret payload over a local socket.
3. **Automated Test Suite:**
   * Round-trip transmission test with a mock deterministic `EntropySource`.
   * Single-bit tamper test (verifying MAC rejection and buffer zeroization).
   * Replay attack test (verifying rejection of duplicate/older `PageIndex`).
   * Dropped-page desync test (verifying table alignment does not drift).
   * Health-check fault injection test (feeding constant bytes to trigger RCT/APT halt).
   * Table zeroization verification test (confirming consumed bytes are overwritten with `0x00` on disk).
