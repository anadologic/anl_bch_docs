# AnadoLogic BCH Encoder/Decoder

**Correct up to 12 bit errors per 512-byte sector in FPGA logic.** The encoder appends 21 bytes of parity. The decoder returns the payload and an ordered correction result for each sector.

`anl_bch` · **Version 1.0.0** · 29 December 2026

[Product datasheet (PDF)](docs/anl_bch_datasheet.pdf) · [Release notes](CHANGELOG.md)

[Integration and bit order](docs/integration.md) · [Simulation and timing](reports/verification.md) · [Nexys A7 measurements](reports/validation.md)

The encoder and ten-lane decoder together sustained **768.47 Mb/s of payload** over one million sectors at 100 MHz. A second million-sector test with downstream stalls sustained **590.63 Mb/s**. Both runs completed without byte or status mismatches. [See the FPGA counters and test conditions](reports/validation.md).

![BCH encoder and decoder data paths](docs/images/architecture.svg)

| Parameter | Value |
| --- | --- |
| Format | Shortened binary BCH(4264,4096), GF(2¹⁴) |
| Interface | 8-bit AXI4-Stream with backpressure, MSB first |
| Encoder | 512 bytes in, 533 bytes out |
| Decoder | 533 bytes in, 512 bytes out, correction count and detected-failure flag |
| Parallelism | 1–16 Chien search lanes at synthesis time, default 10 |
| Implementation | Portable VHDL-93, one clock, on-chip storage |

The correction limit applies to the complete codeword, including parity. Buffer the output until its status arrives. Errors beyond the correction radius can lead to miscorrection. This is a sector codec for integration into a storage or communications system. NAND bus timing, spare-area layout, erased-page policy and bad-block management belong to the controller.

## Engineering evidence

The [Questa test inventory](reports/questa.csv) records the checked configurations. The [implementation report](reports/verification.md) distinguishes timing on the standalone cores from timing on the complete Nexys A7 example. The [hardware results](reports/nexys_a7.csv) cover the ten-lane decoder on the Nexys A7-100T.

Commercial deliveries include RTL, verification sources, the independent reference, build scripts and a Nexys A7 example. This repository contains the public documentation and selected results. [Download the v1.0.0 documentation](https://github.com/anadologic/anl_bch_docs/releases/tag/v1.0.0).

[Documentation notice](NOTICE.md) · [AnadoLogic](https://www.anadologic.com/) · [Contact engineering](mailto:info@anadologic.com)
