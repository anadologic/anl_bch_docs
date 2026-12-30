# AnadoLogic BCH Encoder/Decoder release notes

## 1.0.1 · 30 December 2026

The RTL, constraints and Nexys A7 example are identical to 1.0.0. Existing designs need no change.

- **Verification.** Three new simulations bring the regression to 27. One runs 94 error patterns that take rare paths through the decoder's key-equation solver. The other two reset a busy encoder and a busy decoder 128 times each, at different points, and check that no old data or status returns. The RTL passed all three without changes. See the [verification report](reports/verification.md#injected-rtl-faults).
- **Vivado XSim.** The complete regression also runs in Vivado XSim 2023.2, with the same completion times as QuestaSim.
- **Vivado IP Catalog.** The encoder and decoder are supplied as packaged IPs with AXI4-Stream, clock and reset interfaces. See the [routed results for nine families](reports/verification.md#ip-catalog-packages).
- **License.** Individuals and organizations can purchase the IP and use it with no limit on projects, products, units, sites or locations. Redistribution, resale and sharing are prohibited. The complete license is published with the public documentation so it can be read before purchase.

## 1.0.0 · 29 December 2026

The first commercial release provides separate VHDL-93 encoder and decoder entities for 512-byte sectors. The encoder appends 21 parity bytes. The decoder corrects up to twelve errors across the complete 533-byte word. The [datasheet](docs/anl_bch_datasheet.pdf) and [integration guide](docs/integration.md) describe the bit order, handshakes and status interface.

### Verified configurations

| Check | Result |
| --- | --- |
| [QuestaSim 10.7c](reports/verification.md) | All 24 simulations passed, including decoder lane counts 1 through 16. |
| [Vivado 2023.2](reports/verification.md#vivado-20232) | The encoder, one-lane and ten-lane decoders and complete Nexys A7-100T design met 100 MHz on XC7A100T-1CSG324. |
| [Nexys A7-100T](reports/validation.md) | At ten lanes, all 4,264 single positions and 9,088,716 distinct pairs passed on one all-zero word. The encoder/decoder chain sustained 768.47 Mb/s continuously and 590.63 Mb/s with stalls over one million sectors each. |

### Integrating this version

- The active-low `arst_n` input is synchronous. Hold it low for at least two rising edges. Reset discards in-flight data and status.
- Each input buffers a complete sector before processing. Early or missing `TLAST` discards the malformed sector. Output latency differs from a streaming encoder that forwards data immediately.
- Capture every `ecc_status_valid` pulse. Hold each output sector until its matching status arrives. A failure (`0x20`) invalidates the sector. Errors beyond twelve can produce an incorrect valid word.
- The decoder now handles a three-error locator with a missing intermediate coefficient and a full twelve-error locator. The [verification report](reports/verification.md) identifies both regression patterns.
- The decoder missed timing in the experimental 200 MHz build. The reported performance applies to the 100 MHz example. NAND protocol, page layout and media management remain outside this codec.
