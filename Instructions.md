# thm instructions

| Mnemonic | Opcode | Bytecode | Op. 1 | Op. 2 | Op. 3 | Len | Flags |  Effect | Condition |
|----------|--------|----------|-------|-------|-------|----:|-------| --------|-----------|
| NOP      | NOP    | 0x00     |       |       |       |     |       | pc = pc + 1 | |
| HALT     | HALT   | 0x01     |       |       |       |     |       | stop | |
| PANIC    | PANIC  | 0x02     |       |       |       |     |       | panic | |
| ADD      | ADR    | 0x05     | r1    | r2    |       | 3   | nz    | r1 = r1 + r2 | |
|          | ADI    |          | r1    | imm4  |       | 6   | nz    | r1 = r1 + imm4 | |
| SUB      |        |          | r1    | r2    |       | 3   | nz    | r1 = r1 - r2 | |
|          |        |          | r1    | imm4  |       | 6   | nz    | r1 = r1 - imm4 | |
| MUL      |        |          | r1    | r2    |       | 3   | nz    | r1 = r1 * r2 | |
|          |        |          | r1    | imm4  |       | 6   | nz    | r1 = r1 * imm4 | |
| DIV      |        |          | r1    | r2    | r3    | 3   | nz    | r1 = r1 / r3; r2 = r1 % r3 | |
|          |        |          | r1    | r2    | imm4  | 8   | nz    | r1 = r1 / imm4; r2 = r1 % imm4 | |
| LOAD     | LDI    | 0x03     | r1    | imm4  |       | 6   | nz    | r1 = imm4 | |
|          | LDA    | 0x03     | r1    | addr  |       | 6   | nz    | r1 = *addr | |
|          | LDAO   |          | r1    | r2    | addr  | 7   | nz    | r1 = *(r2 + addr) | |
|          | LDAO   |          | r1    | r2    | imm4  | 7   | nz    | r1 = *(r2 + imm4) | |
|          | LDRO   |          | r1    | r2    | r3    | 4   | nz    | r1 = *(r2 + r3) | |
| STORE    | STI    |          | r1    | imm4  |       | 6   |       | *imm4 = r1 | |
|          | STI    |          | r1    | addr  |       | 6   |       | *addr = r1 | |
| JMP      | JR     |          | off   |       |       | 2   |       | pc = pc + off | |
|          | JA     |          | addr  |       |       | 5   |       | pc = cs + addr | |
| JE       | JRE    |          | off   |       |       | 2   |       | pc = pc + off | z |
|          | JAE    |          | addr  |       |       | 5   |       | pc = cs + addr | z |
| JNE      | JNR    |          | off   |       |       | 2   |       | pc = pc + off | !z |
|          | JNA    |          | addr  |       |       | 5   |       | pc = cs + addr | !z |
| JLT      | JLTR   |          | off   |       |       | 2   |       | pc = pc + off | n & !z |
|          | JLTA   |          | addr  |       |       | 5   |       | pc = cs + addr | n & !z |
| JLE      | JLER   |          | off   |       |       | 2   |       | pc = pc + off | n \| z |
|          | JLEA   |          | addr  |       |       | 5   |       | pc = cs + addr | n \| z |
| JGT      | JGTR   |          | off   |       |       | 2   |       | pc = pc + off | !n & !z |
|          | JGTA   |          | addr  |       |       | 5   |       | pc = cs + addr | !n & !z |
| JGE      | JGER   |          | off   |       |       | 2   |       | pc = pc + off | !n \| z |
|          | JGEA   |          | addr  |       |       | 5   |       | pc = cs + addr | !n \| z |
| JA       | JA     | 0x07     | addr  |       |       | 5   |       | pc = addr | |
|          | JA     | 0x07     | imm   |       |       | 5   |       | pc = imm | |
| MOV      | MOV    | 0x04     | r1    | r2    |       | 3   | nz    | r1 = r2 | |
|          | MOI    |          | r1    | imm4  |       | 6   | nz    | r1 = imm4 | |
|          | MOI    |          | r1    | addr  |       | 6   | nz    | r1 = *addr | |
| CMP      | CMP    | 0x06     | r1    | r2    |       | 3   | nz    | z = r1 == r2; n = r1 < r2 | |
|          | CMI    |          | r1    | imm1  |       | 2   | nz    | z = r1 == imm1; n = r1 < imm1 | |
| INC      | INC    | 0x0A     | r1    |       |       | 1   | nz    | r1 = r1 + 1 | |
| DEC      | DEC    | 0x0B     | r1    |       |       | 1   | nz    | r1 = r1 - 1 | |
| CALL     |        |          |       |       |       |     |       | | |
| RET      |        |          |       |       |       |     |       | | |
