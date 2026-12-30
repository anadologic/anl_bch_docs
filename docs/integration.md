# BCH integration guide

[Overview](../README.md) · [Verification](../reports/verification.md) · [Nexys A7](../reports/validation.md)

## Codeword format

One AXI4-Stream transfer carries one byte. A sector consists of 512 payload bytes followed by 21 parity bytes. The encoder preserves the incoming byte order. Bit 7 of byte 0 is the first coefficient transmitted, bit 0 of byte 532 the last. There is no byte swapping, scrambling, inversion or implicit spare-area padding.

| Property | Value |
| --- | --- |
| Code | Shortened binary BCH(4264,4096), correction radius 12 bits |
| Field | GF(2¹⁴) with primitive polynomial x¹⁴ + x⁵ + x³ + x + 1 (`0x402B`) |
| Generator | Degree 168, roots α¹ through α²⁴ and their binary conjugates |
| Generator, including leading term | `0x14062dbea9869b262cd23a39069528fe7d7d11905a5` |
| Systematic parity | Remainder of the payload polynomial multiplied by x¹⁶⁸, divided by the generator over GF(2) |

Count errors across all 4,264 bits. For example, eleven errors in the data and one in parity consume the entire correction capability. Return only the 512 payload bytes from the decoder. A controller using raw NAND must allocate 21 spare bytes per sector and handle its own erased-sector conventions, page layout, bad-block metadata and media interface.

## Clock, reset and handshakes

The VHDL-93 entities are `bch_encoder` and `bch_decoder`. Both use one rising-edge clock. **The current design samples the active-low `arst_n` input synchronously.** Drive it from the same clock domain, hold low for at least two rising edges at startup or to flush a session, and discard outstanding payload and status on reset. The board wrapper conditions the asynchronous reset button. The port name is retained for compatibility.

| Port | Direction | Contract |
| --- | --- | --- |
| `clk`, `arst_n` | In | Single clock and synchronous active-low reset |
| `s_axi_data_tdata[7:0]`, `s_axi_data_tvalid`, `s_axi_data_tlast` | In | Hold the byte, valid and last until accepted |
| `s_axi_data_tready` | Out | Input capacity available |
| `m_axi_data_tdata[7:0]`, `m_axi_data_tvalid`, `m_axi_data_tlast` | Out | Payload or codeword. Data and last are meaningful when valid is high. |
| `m_axi_data_tready` | In | Accept the presented byte |
| `event_frame_started` | Out | One-cycle pulse for the first accepted byte, including malformed sectors |
| `event_tlast_unexpected` | Out | Last arrived early. Discard the partial sector. |
| `event_tlast_missing` | Out | Last absent at the expected final byte. Discard until the next accepted last. |
| `ecc_status_valid`, `ecc_status[5:0]` | Decoder out | One ordered result per completed output sector. There is no status ready input. |

A transfer occurs on a rising edge with valid and ready high. Assert last on the **512th** accepted encoder input byte or the **533rd** decoder input byte. Last is ignored when there is no transfer. The two input banks admit complete sectors before processing. A malformed sector produces no output or decoder status. A missing last followed by silence needs a terminating transfer with last or a reset. Keep accepting older in-flight results during recovery.

## Vivado IP Catalog

The customer package includes both entities in its `ip/` folder as `anadologic.com:ip:anl_bch_encoder:1.0` and `anadologic.com:ip:anl_bch_decoder:1.0`. Add that folder as an IP repository in Vivado. The streams appear as the AXI4-Stream interfaces `s_axi_data` and `m_axi_data`, both on `clk` with the active-low reset `arst_n`. The reset is synchronous, so drive it from a Processor System Reset block or other logic on the same clock.

The decoder dialog sets the number of Chien search lanes from 1 through 16. The event and status outputs are plain ports. Each stream byte carries TLAST and no TKEEP. Between AMD stream blocks set TDATA to one byte and enable TLAST.

## Decoder scheduling and status

`g_NOF_CHIEN_CORE` is a synthesis-time integer from 1 through 16, default 10. A shared syndrome calculator and RiBM solver feed round-robin Chien searches. Each lane owns its data memory and a 512-byte output FIFO. The next sector assigned to a busy lane waits until its predecessor retires. Reducing the lane count saves logic and memory and can increase input backpressure.

The decoder checks the locator degree against the number of roots inside the transmitted word. It also divides the corrected word, including parity, by the BCH generator and checks for a zero residual.

| Status when `ecc_status_valid = 1` | Interpretation |
| --- | --- |
| `0x00` | No errors detected |
| `0x01` through `0x0C` | Count of corrected locations, including any in the parity field |
| `0x20` | Detected decoding failure. Discard the associated output. The low bits are zero. |

**Buffer each output sector until its status arrives.** The decoder can emit the payload before it finishes scanning parity. Status follows the matching output last handshake and completion of the search, in issue order. Its delay is variable. Data for a later sector can overlap an earlier sector's status. A consumer should queue completed sectors and retire the oldest entry on each status pulse.

For more than 12 errors the decoder can report failure or converge to a different valid codeword. Applications requiring independent integrity detection should verify a separate end-to-end check. The core does not implement a NAND controller, an erased-page heuristic, a register bus, or cross-clock buffering.
