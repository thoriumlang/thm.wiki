# thm instructions
| Mnemonic | Opcode | Bytecode | Operand 1 | Operand 2   | Operand 3 | Length | Flags updated |  Effect | Condition |
|----------|--------|----------|-----------|-------------|-----------|-------:|---------------| --------|-----------|
| NOP      | NOP    | 0x00     |           |             |           |        |               |  pc = pc + 1 | |
| HALT     | HALT   | 0x01     |           |             |           |        |               |  stop | |
| PANIC    | PANIC  | 0x02     |           |             |           |        |               |  panic | |
| ADD      | ADR    |          | r1        | r2          |           | 3      | nz            |  r1 = r1 + r2 | |
|          | ADI    |          | r1        | imm         |           | 6      | nz            |  r1 = r1 + imm | |
| LOAD     | LDI    |          | r1        | imm         |           | 6      | nz            |  r1 = imm | |
|          | LDA    |          | r1        | addr        |           | 6      | nz            |  r1 = *addr | |
|          | LDO    |          | r1        | r2          | addr      | 7      | nz            |  r1 = *addr + r2 | |
| STR      |        |          |           |             |           |        |               |  | |
| JMP      | JR     |          | off       |             |           | 2      |               |  pc = pc + off | |
|          | JA     |          | addr      |             |           | 5      |               |  pc = cs + addr | |
| JE       | JRE    |          | off       |             |           | 2      |               |  pc = pc + off | z |
|          | JAE    |          | addr      |             |           | 5      |               |  pc = cs + addr | z |
| JNE      | JNR    |          | off       |             |           | 2      |               |  pc = pc + off | !z |
|          | JNA    |          | addr      |             |           | 5      |               |  pc = cs + addr | !z |
| JLT      | JLTR   |          | off       |             |           | 2      |               |  pc = pc + off | n & !z |
|          | JLTA   |          | addr      |             |           | 5      |               |  pc = cs + addr | n & !z |
| JLE      | JLER   |          | off       |             |           | 2      |               |  pc = pc + off | n \| z |
|          | JLEA   |          | addr      |             |           | 5      |               |  pc = cs + addr | n \| z |
| JGT      | JGTR   |          | off       |             |           | 2      |               |  pc = pc + off | !n & !z |
|          | JGTA   |          | addr      |             |           | 5      |               |  pc = cs + addr | !n & !z |
| JGE      | JGER   |          | off       |             |           | 2      |               |  pc = pc + off | !n \| z |
|          | JGEA   |          | addr      |             |           | 5      |               |  pc = cs + addr | !n \| z |
| JA       | JA     |          | addr      |             |           | 5      |               |  pc = addr | |
| MOV      | MOV    |          | r1        | r2          |           | 3      | nz            |  r1 = r2 | |
|          | MOI    |          | r1        | imm         |           | 6      | nz            |  r1 = imm | |
|          | MOI    |          | r1        | addr        |           | 6      | nz            |  r1 = addr | |
| CMP      | CMP    |          | r1        | r2          |           | 3      |               |  z = r1 == r2; n = r1 < r2 | |
|          | CMI    |          | r1        |             |           | 1      |               |  z = r1 == imm; n = r1 < imm | |
| INC      | INC    |          | r1        |             |           | 1      | nz            |  r1 = r1 + 1 | |
| DEC      | DEC    |          | r1        |             |           | 1      | nz            |  r1 = r1 - 1 | |
| CALL     |        |          |           |             |           |        |               |  | |
| RET      |        |          |           |             |           |        |               |  | |