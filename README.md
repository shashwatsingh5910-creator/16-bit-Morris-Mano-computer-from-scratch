# 16-bit-Morris-Mano-computer-from-scratch
A 16-bit Morris Mano Basic Computer built from logic gates upward in Logisim, featuring custom RAM, CPU registers, ALU, instruction decoding, hardwired control logic, I/O, and Booth multiplication.

## Features

- Complete Mano Basic Computer instruction set: all 25 instructions implemented and tested (7 memory-reference, 12 register-reference, 6 input/output)
- Registers: AC, IR, DR, TR (16-bit), PC and AR (12-bit), INPR and OUTR (8-bit)
- Status flip-flops: I, S, R, FGI, FGO, IEN
- Hardwired control unit with a sequence counter (T0–T6)
- Working interrupt cycle (IEN/R flip-flops, ION/IOF, interrupt cycle on `R T0`–`R T2`)
- 16-bit ALU built from 16 one-bit slices
- 80 words of 16-bit RAM (five 16-word banks) built from flip-flop memory cells
- Program ROM built from decoders and OR gates
- Booth multiplication running as a stored program across three ROMs, tested and working

## Testing

- All 25 instructions tested.
- Interrupt routine tested.
- Booth multiplication tested. 
