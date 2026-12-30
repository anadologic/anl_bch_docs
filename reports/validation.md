# Nexys A7 hardware validation

29 December 2026, version 1.0.0 · [Overview](../README.md) · [Measured counters](nexys_a7.csv) · [Simulation and timing](verification.md)

**Passed on the Digilent Nexys A7-100T at 100 MHz.** The FPGA completed both million-sector tests with zero payload mismatches and zero incorrect decoder statuses. Two full runs returned identical cycle counts, fault counts and final codewords for all four autonomous tests. The totals below include one full run and one additional PC-generated test set. They exclude repeated runs and short preliminary tests.

Version 1.0.1 leaves the RTL, constraints and board design of 1.0.0 unchanged, so these results apply to both. The board tests were not repeated for 1.0.1.

## Throughput on the FPGA

| Test | Sectors | Injected bit errors | FPGA cycles | Payload (Mb/s) | Coded (Mb/s) |
| --- | ---: | ---: | ---: | ---: | ---: |
| Encoder and decoder, output always ready | 1,000,000 | 5,999,994 | 533,005,825 | **768.4719** | 799.9913 |
| Encoder and decoder, output stalls | 1,000,000 | 5,999,994 | 693,500,647 | **590.6267** | 614.8516 |
| Decoder, every single-bit position | 4,264 | 4,264 | 2,278,023 | 766.6887 | 798.1349 |
| Decoder, every distinct pair | 9,088,716 | 18,177,432 | 4,844,290,939 | 768.4795 | 799.9991 |

The encoder and ten-lane decoder ran in one XC7A100T-1CSG324. A test generator supplied 512-byte payloads. The encoder produced 533-byte codewords. The injector flipped zero through twelve bits in a repeating cycle, using a seeded sequence to choose between bursts and positions spaced 37 bits apart. Each weight occurred at least 76,923 times per run. The FPGA compared each recovered byte, checked frame lengths and checked the correction count for every completed sector. The PC independently regenerated and compared the last injected codeword in each test.

First status arrived after 6,358 clocks (63.58 µs) in both chain tests and after 5,844 clocks (58.44 µs) in both decoder sweeps. The stalled run recorded **181,495,201 cycles** with output valid and ready low. The other three runs recorded zero such cycles.

The rates use the nominal 100 MHz clock and elapsed FPGA cycles from the start of the command's run interval through its final decoder status. This includes pipeline fill, stalls and drain. Payload Mb/s equals `4096 × sectors × 100 / cycles`. Coded Mb/s uses 4,264 bits per sector. USB command and reply time is excluded.

## Coverage and limits

- **Single and double errors.** The decoder received a known all-zero codeword with one or two bits flipped. The sweep covers all 4,264 positions, including parity, and all `4264 × 4263 / 2` unordered pairs on that word. The checker required an all-zero recovered payload and status one or two, respectively. The two-bit sweep took 48.443 seconds.
- **Direct encoder checks.** The PC sent 58 standard and 128 additional sectors through the encoder alone. Each of the 186 replies matched all 533 expected bytes, including independently computed parity.
- **Direct decoder checks.** The PC bypassed the encoder and sent 68 standard codewords. All 62 within the correction radius returned the expected 512 bytes and status, including the sparse three-error and twelve-error regression cases. Six fixed examples with 13, 14, 15, 16, 24 and 50 errors returned detected failure (`0x20`). Their payloads were discarded. Beyond twelve errors a decoder can accept a different valid codeword.
- **Scattered errors.** The PC generated 1,664 additional codewords with 128 cases at each weight from zero through twelve. At each weight, 64 cases sampled the entire word, 32 sampled data, 16 sampled parity and 16 split the weight between data and parity. The PC verified all payloads and correction counts. These samples supplement the two fixed strides in the on-board generator.
- **Recovery.** The PC interrupted a 100,000-sector command while sectors were in flight. Both full runs returned the requested abort flag. The following identity request, sweeps and million-sector runs succeeded without reprogramming.

## Reproducing the measurements

Vivado 2023.2 programmed the FPGA over JTAG. The PC used the J6 serial link at 1 Mbaud, 8N1. The same image ran all tests. Its SHA-256 digest was `a003f51fbe6faa3b952992ba4cbe2e39075d7a33505bf9e85fa067de81e56d51`.

In the [counter table](nexys_a7.csv), E and D denote direct encoder and decoder requests. D rows group results by decimal status. Blank fields are inapplicable or unchecked. S and P are the one- and two-error sweeps. R and T are the continuous and stalled chain tests. The `latency` and `blocked` columns use FPGA clock cycles. Identity and abort requests are excluded from the sector counts.

These measurements cover the standalone BCH codec and the example's internal data path. They do not measure a NAND device, a storage controller or a host serial transfer rate. Other lane counts were exercised in [simulation](verification.md).
