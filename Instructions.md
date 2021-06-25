# thm instructions

| Mnemonic | Opcode | Bytecode | Op. 1 | Op. 2 | Op. 3 | Len | Flags | Effect | Condition |
|----------|--------|----------|-------|-------|-------|----:|-------| -------|-----------|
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
| JUMP     | JLEQ   |          | imm1  |       |       | 2   |       | pc = pc + imm1 | z |
|   local  | JLNE   |          | imm1  |       |       | 2   |       | pc = pc + imm1 | !z |
|          | JLLT   |          | imm1  |       |       | 2   |       | pc = pc + imm1 | !z & n |
|          | JLGT   |          | imm1  |       |       | 2   |       | pc = pc + imm1 | !z & !n |
|          | JLLE   |          | imm1  |       |       | 2   |       | pc = pc + imm1 | z \| n |
|          | JLGE   |          | imm1  |       |       | 2   |       | pc = pc + imm1 | z \| !n |
|   remote | JREQ   |          | addr  |       |       | 5   |       | pc = cs + addr | z |
|          | JRNE   |          | addr  |       |       | 5   |       | pc = cs + addr | !z |
|          | JRLT   |          | addr  |       |       | 5   |       | pc = cs + addr | !z & n |
|          | JRGT   |          | addr  |       |       | 5   |       | pc = cs + addr | !z & !n |
|          | JRLE   |          | addr  |       |       | 5   |       | pc = cs + addr | z \| n |
|          | JRGE   |          | addr  |       |       | 5   |       | pc = cs + addr | z \| !n |
|          | JREQ   |          | imm4  |       |       | 5   |       | pc = cs + imm4 | z |
|          | JRNE   |          | imm4  |       |       | 5   |       | pc = cs + imm4 | !z |
|          | JRLT   |          | imm4  |       |       | 5   |       | pc = cs + imm4 | !z & n |
|          | JRGT   |          | imm4  |       |       | 5   |       | pc = cs + imm4 | !z & !n |
|          | JRLE   |          | imm4  |       |       | 5   |       | pc = cs + imm4 | z \| n |
|          | JRGE   |          | imm4  |       |       | 5   |       | pc = cs + imm4 | z \| !n |
|   absol. | JAEQ   |          | addr  |       |       | 5   |       | pc = addr      | z |
|          | JANE   |          | addr  |       |       | 5   |       | pc = addr      | !z |
|          | JALT   |          | addr  |       |       | 5   |       | pc = addr      | !z & n |
|          | JAGT   |          | addr  |       |       | 5   |       | pc = addr      | !z & !n |
|          | JALE   |          | addr  |       |       | 5   |       | pc = addr      | z \| n |
|          | JAGE   |          | addr  |       |       | 5   |       | pc = addr      | z \| !n |
|          | JAEQ   |          | imm4  |       |       | 5   |       | pc = addr      | z |
|          | JANE   |          | imm4  |       |       | 5   |       | pc = addr      | !z |
|          | JALT   |          | imm4  |       |       | 5   |       | pc = addr      | !z & n |
|          | JAGT   |          | imm4  |       |       | 5   |       | pc = addr      | !z & !n |
|          | JALE   |          | imm4  |       |       | 5   |       | pc = addr      | z \| n |
|          | JAGE   |          | imm4  |       |       | 5   |       | pc = addr      | z \| !n |
| MOV      | MOV    | 0x04     | r1    | r2    |       | 3   | nz    | r1 = r2 | |
|          | MOI    |          | r1    | imm4  |       | 6   | nz    | r1 = imm4 | |
|          | MOI    |          | r1    | addr  |       | 6   | nz    | r1 = *addr | |
| CMP      | CMP    | 0x06     | r1    | r2    |       | 3   | nz    | z = r1 == r2; n = r1 < r2 | |
|          | CMI    |          | r1    | imm1  |       | 2   | nz    | z = r1 == imm1; n = r1 < imm1 | |
| INC      | INC    | 0x0A     | r1    |       |       | 1   | nz    | r1 = r1 + 1 | |
| DEC      | DEC    | 0x0B     | r1    |       |       | 1   | nz    | r1 = r1 - 1 | |
| CALL     |        |          |       |       |       |     |       | | |
| RET      |        |          |       |       |       |     |       | | |
