# Simulation and FPGA implementation

30 December 2026, version 1.0.1 · [Overview](../README.md) · [Simulation inventory](questa.csv) · [Hardware results](validation.md)

## QuestaSim 10.7c and Vivado XSim 2023.2

**All 27 simulations passed in both simulators** on a clean extraction of the customer package. Every test finished at the same simulated time in both. The design compiled as VHDL-93, the testbenches as VHDL-2008. The run checked every completion marker and the simulator errors and warnings. The independent host checker also validated 48 simulated serial transactions. The [physical tests](validation.md) used the same RTL. Version 1.0.1 adds the last three core tests in this table. The others are unchanged from 1.0.0.

| Test | Runs | Coverage |
| --- | ---: | --- |
| Encoder | 1 | 68 sectors, full-byte comparison with independent parity, including backpressure before the first valid output |
| Decoder | 16 | 68 sectors for each lane count 1 through 16, with independent codewords, stalls, malformed sectors, reset and ordered status checks |
| Single errors | 1 | All 4,264 bit positions, one flip per sector, ten lanes, every recovered byte and status checked |
| Encoder to decoder | 2 | 68 sectors with stalls, then 136 sectors with continuous source traffic and no output stalls |
| Nexys A7 example | 4 | UART pin simulations, command handling, direct paths, injection, status, abort and recovery |
| Solver paths | 1 | 94 error patterns of four to twelve bits that make the key-equation solver take its rare branches, ten lanes |
| Reset during activity | 2 | 128 resets of a busy encoder and 128 of a busy three-lane decoder, each followed by two different sectors |

The independent Python model constructs the polynomial over GF(2¹⁴), then performs binary long division. The 68-sector set includes stored MATLAB vectors, zeros, ones, alternating bits, counters and deterministic random data. Error weights zero through twelve cover data, parity, mixed locations and bursts. Directed tests include the sparse-locator pattern at MSB-first offsets 0, 147 and 224 and twelve flips at offsets 0, 37, …, 407. Six selected higher-weight inputs produced the detected-failure result. These six cases cannot establish detection for all patterns beyond the correction radius.

The decoder finds the error locator in twelve steps. A step with a zero discrepancy, followed by further corrections, uses a separate branch. A random pattern of twelve errors does this about once in 1,500 tries. The 94 fixed patterns place the zero at each step in turn. A textbook Berlekamp-Massey calculation in the Python model confirms the path of each pattern before the simulation starts.

The reset tests stop each core at evenly spaced times, from its first input byte until after its first result. They cover partial sectors, sectors being discarded, and output finishing before or after the correction result. Both use the two-clock minimum reset. The next two sectors must return correct bytes and status, with nothing left over from before.

For the board simulation the host compared the signature, command echo, counters, statuses and returned bytes. At 100 clocks per bit the host used nominal timing and bit periods 1.5% shorter and longer. A fourth run at eight clocks per bit exercised the first 4,266 distinct pairs, crossing from first position 0 to first position 1. That run also covered nine single faults, 13 continuous and 39 stalled sectors. It counted 7,247 output cycles with valid asserted and ready low in the stalled test. The [full pair sweep and million-sector tests](validation.md) ran on the FPGA.

## Injected RTL faults

For version 1.0.1, 54 isolated copies of the RTL each received one fault. The core regression rejected 50 of them.

| Source | Injected faults |
| --- | --- |
| Input buffer | Data changed during a stall, early and missing last mishandled or unreported, buffer overfilled, level lost on a simultaneous fill and drain, individual registers left out of the reset |
| Encoder | Output waiting for ready, wrong parity shift, last on the wrong byte, input accepted during parity, individual registers left out of the reset |
| Syndromes and solver | Syndrome state kept between sectors or through a reset, one step too few, wrong branch conditions and updates |
| Search and correction | Wrong bit order, no correction, short scan, parity errors uncounted, wrong locator degree, result checks removed |
| Lane control and status | Status early, unready or out of order, lane never reserved, wrong output lane, individual indices and flags left out of the reset |

The four that passed have no harmful effect. Two remove one of the decoder's two overlapping result checks, and removing both is rejected. One omits clearing a value that is already zero. One releases a lane slightly earlier than necessary, when its data is no longer needed.

The benches of version 1.0.0 missed nine of the 50. The new solver and reset tests close those gaps. The RTL already behaved correctly in each case.

## Vivado 2023.2

These builds were made for version 1.0.0. Version 1.0.1 has the same RTL, constraints and board design.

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

### IP Catalog packages

Each IP carries byte copies of the VHDL in `rtl/`. The packager stops if they differ. For version 1.0.1 both catalog entries were instantiated, synthesized, placed and routed out of context at 100 MHz for one part in each listed family. The decoder used its default ten lanes. Slack is setup / hold in ns.

| Family | Part | Encoder LUTs | Encoder slack | Decoder LUTs | Decoder registers | Decoder BRAM | Decoder slack |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Artix-7 | `xc7a100tcsg324-1` | 217 | +2.999 / +0.124 | 6,812 | 8,979 | 10.5 | +0.071 / +0.074 |
| Zynq-7000 | `xc7z020clg484-1` | 217 | +3.042 / +0.117 | 6,809 | 8,979 | 10.5 | +0.120 / +0.073 |
| Spartan-7 | `xc7s50csga324-1` | 217 | +2.944 / +0.124 | 6,804 | 8,979 | 10.5 | +0.021 / +0.075 |
| Kintex-7 | `xc7k70tfbv676-1` | 217 | +4.399 / +0.081 | 6,799 | 8,979 | 10.5 | +0.865 / +0.058 |
| Virtex-7 | `xc7vx485tffg1157-1` | 217 | +4.488 / +0.081 | 6,801 | 8,979 | 10.5 | +0.996 / +0.072 |
| Kintex UltraScale | `xcku025-ffva1156-1-c` | 215 | +5.951 / +0.056 | 6,768 | 8,947 | 10.5 | +2.053 / +0.053 |
| Kintex UltraScale+ | `xcku3p-ffvb676-2-e` | 214 | +6.719 / +0.044 | 6,763 | 8,947 | 10.5 | +5.262 / +0.040 |
| Artix UltraScale+ | `xcau20p-ffvb676-1-e` | 215 | +6.780 / +0.044 | 6,765 | 8,947 | 10.5 | +4.580 / +0.038 |
| Zynq UltraScale+ | `xczu3eg-sbva484-1-e` | 214 | +6.110 / +0.048 | 6,767 | 8,947 | 10.5 | +4.891 / +0.040 |

These runs contain each core alone and exclude paths through the ports. They use the default IP synthesis settings, so the Artix-7 results differ slightly from the standalone table above. **The ten-lane decoder has little setup margin at 100 MHz on the slower 7-series parts.** Check timing in the complete design. Only the Artix-7 design ran on a board, using the same VHDL as entities.

The decoder dialog accepted lane counts of 1, 4 and 16. It rejected 0, 17 and text.

Both IPs were also placed in one Vivado block design with an AMD AXI4-Stream width converter and three AMD AXI4-Stream Data FIFOs. The design validated. In XSim, a separate bench sent 39 sectors through the encoder, flipped 234 bits in the codewords and passed them to a four-lane decoder. Each correction count from zero through twelve occurred three times. All payload bytes and counts were correct. This is a behavioral simulation, and the block design is not part of the delivery.
