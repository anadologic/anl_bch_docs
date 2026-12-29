# Nexys A7 hardware validation

[Overview](../README.md) · [Verification and timing](verification.md)

**Physical tests pending.** The reference image has been built for the Nexys A7-100T. The following table is the proposed bench campaign. Each count is a test target. No physical result is claimed.

| Check | Target | Acceptance |
| --- | ---: | --- |
| Standalone encoder | 58 sectors | Compare 533 output bytes per sector with independent parity and payload. |
| Standalone decoder | 68 sectors | Compare 512 recovered bytes and status for correctable samples. Check detected failure for six fixed samples above the correction radius. |
| Single-bit sweep | 4,264 sectors | Every possible error location on an all-zero codeword. Expect count one. |
| Two-bit sweep | 9,088,716 sectors | Every unordered pair of different error locations on the same word. Expect count two. |
| Continuous chain | 1,000,000 sectors | Reproducible payloads and zero through twelve distinct flips. Compare all output bytes and correction counts. |
| Stalled chain | 1,000,000 sectors | Same checks with downstream stalls. Record observable backpressure. |
| Recovery | One interrupted run | Abort traffic in flight and resume with a fresh session. |

## Setup and measurement

The Nexys A7 uses an XC7A100T-1CSG324, a 100 MHz clock and J6 USB for programming and UART. The host sends independent encoder and decoder requests over a 1 Mbaud, 8N1 connection. Autonomous tests count accepted transfers in FPGA logic. The PC verifies the last injected codeword, sector totals, flip totals, byte mismatches and status mismatches. No external NAND, Ethernet peer or processor is required.

The physical report will identify the programming image, campaign parameters, pass and failure counts, latency, and throughput derived from elapsed FPGA clock cycles. Simulation of the example verifies the host protocol. It does not measure a physical USB link or a storage device.
