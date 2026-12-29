# Simulation and FPGA implementation

29 December 2026 · [Overview](../README.md) · [Simulation inventory](questa.csv) · [Hardware results](validation.md)

## QuestaSim 10.7c

**24 simulations passed** on a clean source export. The design compiled as VHDL-93, the testbenches as VHDL-2008. The run checked every completion marker and the simulator error and warning summaries. The independent host checker also validated 48 simulated serial transactions. The [physical tests](validation.md) used the same RTL.

| Test | Runs | Coverage |
| --- | ---: | --- |
| Encoder | 1 | 68 sectors, full-byte comparison with independent parity, including backpressure before the first valid output |
| Decoder | 16 | 68 sectors for each lane count 1 through 16, with independent codewords, stalls, malformed sectors, reset and ordered status checks |
| Single errors | 1 | All 4,264 bit positions, one flip per sector, ten lanes, every recovered byte and status checked |
| Encoder to decoder | 2 | 68 sectors with stalls, then 136 sectors with continuous source traffic and no output stalls |
| Nexys A7 example | 4 | UART pin simulations, command handling, direct paths, injection, status, abort and recovery |

The independent Python model constructs the polynomial over GF(2¹⁴), then performs binary long division. The 68-sector set includes stored MATLAB vectors, zeros, ones, alternating bits, counters and deterministic random data. Error weights zero through twelve cover data, parity, mixed locations and bursts. Directed tests include the sparse-locator pattern at MSB-first offsets 0, 147 and 224 and twelve flips at offsets 0, 37, …, 407. Six selected higher-weight inputs produced the detected-failure result. These six cases cannot establish detection for all patterns beyond the correction radius.

For the board simulation the host compared the signature, command echo, counters, statuses and returned bytes. At 100 clocks per bit the host used nominal timing and bit periods 1.5% shorter and longer. A fourth run at eight clocks per bit exercised the first 4,266 distinct pairs, crossing from first position 0 to first position 1. That run also covered nine single faults, 13 continuous and 39 stalled sectors. It counted 7,247 output cycles with valid asserted and ready low in the stalled test. The [full pair sweep and million-sector tests](validation.md) ran on the FPGA.

## Vivado 2023.2

**Nexys A7-100T, XC7A100T-1CSG324, 100 MHz.** All four routed designs met the setup, hold and pulse-width checks. The first three rows are out-of-context measurements of internal timing. The last includes the clock and board I/O, both cores, UART, independent traffic generator, error injector, checker, counters and trace memory.

| Configuration | LUTs | Registers | BRAM tiles | DSP | Setup (ns) | Hold (ns) | Pulse (ns) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Encoder | 223 | 211 | 0.5 | 0 | +3.165 | +0.101 | +4.500 |
| Decoder, 1 lane | 2,524 | 3,245 | 1.5 | 0 | +0.654 | +0.098 | +4.500 |
| Decoder, 10 lanes | 6,804 | 8,979 | 10.5 | 0 | +0.185 | +0.071 | +4.500 |
| Complete board design | 8,538 | 10,636 | 11 | 0 | +0.249 | +0.036 | +3.750 |

The board has one 100 MHz clock, zero routing errors, zero missing clocks and zero unconstrained internal endpoints. The final design-rule and methodology reports list no violations. The unwaived CDC report identifies the three-stage serial input and four-stage reset synchronizers as informational CDC-3 and CDC-9. All five interstage paths are timed. The two asynchronous inputs and four LED indicators have explicit exceptions. The transmit port has a maximum path delay constraint of 10 ns. Review these constraints and the small hold margin when changing the integration or device.

Vivado warned that the vectorless power estimate depends on assumed reset activity. Power has not been measured.

Standalone builds omit physical pins and configuration bank properties. Their pin routing and voltage warnings apply to that analysis context. The full board project includes package pins, clock, I/O standards and voltage settings.

An optional 200 MHz standalone trial produced setup slack of +0.089 ns for the encoder, −1.526 ns for the one-lane decoder and −1.856 ns for the ten-lane decoder. **200 MHz is outside the qualified decoder configurations.** At 100 MHz the theoretical byte-interface ceiling is 800 Mb/s before overhead, equivalent to 768.48 Mb/s of payload for uninterrupted codewords. The [complete chain sustained 768.47 Mb/s](validation.md) with the output continuously ready.
