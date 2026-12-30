# AnadoLogic BCH Encoder/Decoder

**Correct up to 12 bit errors per 512-byte sector in FPGA logic.** The encoder appends 21 bytes of parity. The decoder returns the payload and an ordered correction result for each sector.

`anl_bch` · **Version 1.0.1** · 30 December 2026

[Product datasheet (PDF)](docs/anl_bch_datasheet.pdf) · [Download v1.0.1 documentation](https://github.com/anadologic/anl_bch_docs/releases/download/v1.0.1/anl_bch_docs_v1.0.1.zip) · [License](LICENSE) · [Release notes](CHANGELOG.md)

[Integration and bit order](docs/integration.md) · [Simulation and timing](reports/verification.md) · [Nexys A7 measurements](reports/validation.md)

The encoder and ten-lane decoder together sustained **768.47 Mb/s of payload** over one million sectors at 100 MHz. A second million-sector test with downstream stalls sustained **590.63 Mb/s**. Both runs completed without byte or status mismatches. [See the FPGA counters and test conditions](reports/validation.md). Version 1.0.1 leaves the RTL and board design of 1.0.0 unchanged, so these results apply to both.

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

The [simulation inventory](reports/questa.csv) records the checked configurations, which pass in QuestaSim 10.7c and Vivado XSim 2023.2. The [implementation report](reports/verification.md) distinguishes timing on the standalone cores from timing on the complete Nexys A7 example. It also lists 54 injected faults and routed results for nine AMD families. The [hardware results](reports/nexys_a7.csv) cover the ten-lane decoder on the Nexys A7-100T.

## Commercial IP

The licensed package includes the VHDL-93 source, two Vivado IP Catalog packages, self-checking tests for QuestaSim and Vivado XSim, the independent reference, build scripts and a Nexys A7 example. Individuals and organizations can purchase the IP. The purchaser may use and modify it indefinitely, with no limit on projects, products, units, sites or locations, and may sell finished products that contain it.

The IP itself may not be redistributed, resold or shared with any other party. Read the complete [commercial license](LICENSE) before purchase. It disclaims warranties and limits liability to the extent permitted by law. This public repository contains documentation and test results. [Contact AnadoLogic](mailto:info@anadologic.com) to purchase.

[Documentation notice](NOTICE.md) · [AnadoLogic](https://www.anadologic.com/) · [Contact engineering](mailto:info@anadologic.com)
