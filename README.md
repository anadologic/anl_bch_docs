# AnadoLogic BCH Encoder/Decoder

**Correct up to 12 bit errors per 512-byte sector in FPGA logic.** The encoder appends 21 bytes of parity. The decoder returns the payload and an ordered correction result for each sector.

`anl_bch` · Engineering preview · Physical validation pending

[Integration and bit order](docs/integration.md) · [Simulation and timing](reports/verification.md) · [Nexys A7 validation plan](reports/validation.md)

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

The [Questa test inventory](reports/questa.csv) records the checked configurations. The [implementation report](reports/verification.md) distinguishes timing on the standalone cores from timing on the complete Nexys A7 example. A successful FPGA build does not establish physical operation or sustained throughput.

Commercial deliveries include RTL, verification sources, the independent reference, build scripts and a Nexys A7 example. This repository contains the public documentation and selected results.

[Documentation notice](NOTICE.md) · [AnadoLogic](https://www.anadologic.com/) · [Contact engineering](mailto:info@anadologic.com)
