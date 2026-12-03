<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/a93da879-dcb6-439d-8bcb-8425b874ecb6" /># 16-bit-Morris-Mano-computer-from-scratch
A 16-bit Morris Mano Basic Computer built from logic gates upward in Logisim, featuring custom RAM, CPU registers, ALU, instruction decoding, hardwired control logic, I/O, and Booth multiplication.

## Features

- Full Mano Basic Computer organization: AC, IR, DR, TR (16-bit), PC and AR (12-bit), INPR and OUTR (8-bit)
- Status flip-flops: I, S, R, FGI, FGO, IEN
- Hardwired control unit with a sequence counter (T0–T6)
- Memory-reference, register-reference and I/O instructions
- Interrupt support: interrupt cycle (`R T0`–`R T2`), IEN and R flip-flops, ION/IOF
- 16-bit ALU built from 16 one-bit slices
- 80 words of 16-bit RAM (five 16-word banks) built from flip-flop memory cells
- Program ROM built from decoders and OR gates
- Booth multiplication running as a stored program

## Getting started

1. Install [Logisim 2.7.1](http://www.cburch.com/logisim/).
2. Open `16-bit-Morris-Mano-computer-from-scratch.circ`. The project opens on the main circuit, `CU Bus`.
3. Use the Poke tool to set inputs, and enable the clock with Simulate → Ticks Enabled.

## Architecture

`CU Bus` is the top-level CPU. It connects the registers, the ALU, the memory banks, the ROMs, the sequence counter and the control logic.

| Circuit | Purpose |
|---|---|
| `CU Bus` | Top-level CPU: registers, bus, control unit, interrupt logic |
| `Sequence Counter` | Timing signals T0–T6 |
| `16 stage ALU` | 16-bit ALU made of 16 `Arithmetic circuit` slices |
| `Arithmetic circuit` | One-bit ALU slice (full adder + 4:1 multiplexers) |
| `FULL ADDER`, `Half Adder` | Adder building blocks |
| `4 stage incrementer` | 4-bit incrementer from half adders (used in the PC) |
| `AC register 16 bit` | 16-bit register with load, increment and clear |
| `PC register 12 bit` | 12-bit register (PC, AR) |
| `8 bit input register` | 8-bit register (INPR, OUTR) |
| `RAM 16*16` | 16-word × 16-bit RAM bank |
| `RAM 16*8`, `RAM word 8 bit` | 8-bit-wide RAM and word building blocks |
| `Memory Cell RAM` | One-bit memory cell (D flip-flop based) |
| `2*4 Decoder`, `4*16 Decoder` | Address and select decoding |
| `4: 1`, `8:1`, `16:1 Multiplexer` | Multiplexer family |
| `Booth-1`, `Booth-2`, `Booth-3` | 16-word program ROMs for Booth multiplication |
| `ROM 16 *16`, `Main Memory System` | Standalone/test circuits, not used by `CU Bus` |

## Booth multiplication

Booth's algorithm runs as a stored program from ROM, using a 16-iteration loop.

| Item | Location |
|---|---|
| ROM 1 / 2 / 3 | `1101 0000` / `1110 0000` / `1111 0000` |
| Multiplicand | RAM word 64 |
| Multiplier, then low half of the product | RAM word 65 |
| Loop counter | RAM word 75, set manually to −16 (`FFF0`) |

**To run**

1. Open `CU Bus` and clear the machine.
2. Store the multiplicand in word 64 and the multiplier in word 65.
3. Set word 75 to `FFF0` (−16). The program counts it up to 0, giving 16 iterations.
4. Start execution at ROM 1 (`1101 0000`).
5. Enable clock ticks and let it run until it halts.
6. Read the product from word 65.

**Tested**

| Multiplicand | Multiplier | Result |
|---|---|---|
| 4 | 4 | 16 |
| 6 | 6 | 36 |
| |

## Screenshots

<img width="1920" height="1080" alt="Screenshot From 2026-12-03 11-28-37" src="https://github.com/user-attachments/assets/b62bae2e-7ad3-466b-951b-72351d348827" />

<img width="9761" height="8927" alt="SIM" src="https://github.com/user-attachments/assets/30aee308-e151-46a6-8f4a-d41d62320d72" />

<img width="1599" height="899" alt="WhatsApp Image 2026-06-27 at 10 46 08 PM" src="https://github.com/user-attachments/assets/aa2127f6-0378-49cf-94f8-7425db1f49bb" />




## What I learned

Building a complete computer from gates upward taught me how instructions execute at the digital-logic level: memory addressing, register transfers, ALU design, instruction decoding, hardwired control, interrupts and I/O.

## Tools

Logisim 2.7.1
