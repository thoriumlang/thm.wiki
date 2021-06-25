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
| JL       | JL     |          | imm1  |       |       | 2   |       | pc = pc + imm1 | |
| JLEQ     | JLEQ   |          | imm1  |       |       | 2   |       | pc = pc + imm1 | z |
| JLNE     | JLNE   |          | imm1  |       |       | 2   |       | pc = pc + imm1 | !z |
| JLLT     | JLLT   |          | imm1  |       |       | 2   |       | pc = pc + imm1 | !z & n |
| JLGT     | JLGT   |          | imm1  |       |       | 2   |       | pc = pc + imm1 | !z & !n |
| JLLE     | JLLE   |          | imm1  |       |       | 2   |       | pc = pc + imm1 | z \| n |
| JLGE     | JLGE   |          | imm1  |       |       | 2   |       | pc = pc + imm1 | z \| !n |
| J        | J      |          | addr  |       |       | 5   |       | pc = cs + addr | |
| JEQ      | JREQ   |          | addr  |       |       | 5   |       | pc = cs + addr | z |
| JNE      | JRNE   |          | addr  |       |       | 5   |       | pc = cs + addr | !z |
| JLT      | JRLT   |          | addr  |       |       | 5   |       | pc = cs + addr | !z & n |
| JGT      | JRGT   |          | addr  |       |       | 5   |       | pc = cs + addr | !z & !n |
| JLE      | JRLE   |          | addr  |       |       | 5   |       | pc = cs + addr | z \| n |
| JGE      | JRGE   |          | addr  |       |       | 5   |       | pc = cs + addr | z \| !n |
| J        | J      |          | imm4  |       |       | 5   |       | pc = cs + imm4 | |
| JEQ      | JREQ   |          | imm4  |       |       | 5   |       | pc = cs + imm4 | z |
| JNE      | JRNE   |          | imm4  |       |       | 5   |       | pc = cs + imm4 | !z |
| JLT      | JRLT   |          | imm4  |       |       | 5   |       | pc = cs + imm4 | !z & n |
| JGT      | JRGT   |          | imm4  |       |       | 5   |       | pc = cs + imm4 | !z & !n |
| JLE      | JRLE   |          | imm4  |       |       | 5   |       | pc = cs + imm4 | z \| n |
| JGE      | JRGE   |          | imm4  |       |       | 5   |       | pc = cs + imm4 | z \| !n |
| JAEQ     | JAEQ   |          | addr  |       |       | 5   |       | pc = addr      | |
| JA       | JA     |          | addr  |       |       | 5   |       | pc = addr      | z |
| JANE     | JANE   |          | addr  |       |       | 5   |       | pc = addr      | !z |
| JALT     | JALT   |          | addr  |       |       | 5   |       | pc = addr      | !z & n |
| JAGT     | JAGT   |          | addr  |       |       | 5   |       | pc = addr      | !z & !n |
| JALE     | JALE   |          | addr  |       |       | 5   |       | pc = addr      | z \| n |
| JAGE     | JAGE   |          | addr  |       |       | 5   |       | pc = addr      | z \| !n |
| JA       | JA     |          | imm4  |       |       | 5   |       | pc = addr      | |
| JAEQ     | JAEQ   |          | imm4  |       |       | 5   |       | pc = addr      | z |
| JANE     | JANE   |          | imm4  |       |       | 5   |       | pc = addr      | !z |
| JALT     | JALT   |          | imm4  |       |       | 5   |       | pc = addr      | !z & n |
| JAGT     | JAGT   |          | imm4  |       |       | 5   |       | pc = addr      | !z & !n |
| JALE     | JALE   |          | imm4  |       |       | 5   |       | pc = addr      | z \| n |
| JAGE     | JAGE   |          | imm4  |       |       | 5   |       | pc = addr      | z \| !n |
| MOV      | MOV    | 0x04     | r1    | r2    |       | 3   | nz    | r1 = r2 | |
|          | MOI    |          | r1    | imm4  |       | 6   | nz    | r1 = imm4 | |
|          | MOI    |          | r1    | addr  |       | 6   | nz    | r1 = *addr | |
| CMP      | CMP    | 0x06     | r1    | r2    |       | 3   | nz    | z = r1 == r2; n = r1 < r2 | |
|          | CMI    |          | r1    | imm1  |       | 2   | nz    | z = r1 == imm1; n = r1 < imm1 | |
| INC      | INC    | 0x0A     | r1    |       |       | 1   | nz    | r1 = r1 + 1 | |
| DEC      | DEC    | 0x0B     | r1    |       |       | 1   | nz    | r1 = r1 - 1 | |
| CALL     |        |          |       |       |       |     |       | | |
| RET      |        |          |       |       |       |     |       | | |
