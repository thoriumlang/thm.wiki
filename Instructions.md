# thm instructions

| Mnemonic | Op. 1 | Op. 2 | Op. 3 | Effect                         | Flags | Condition | Opcode | Bytecode | Len |
|----------|-------|-------|-------| -------------------------------|-------|-----------|--------|----------|----:|
| NOP      |       |       |       | pc = pc + 1                    |       |           | NOP    | 0x00     | 1   |
| HALT     |       |       |       | stop                           |       |           | HALT   | 0x01     | 1   |
| PANIC    |       |       |       | panic                          |       |           | PANIC  | 0x02     | 1   |
| ADD      | r1    | r2    |       | r1 = r1 + r2                   | nz    |           | ADD    | 0x05     | 3   |
| ADD      | r1    | imm4  |       | r1 = r1 + imm4                 | nz    |           |        |          | 6   |
| SUB      | r1    | r2    |       | r1 = r1 - r2                   | nz    |           |        |          | 3   |
| SUB      | r1    | imm4  |       | r1 = r1 - imm4                 | nz    |           |        |          | 6   |
| MUL      | r1    | r2    |       | r1 = r1 * r2                   | nz    |           |        |          | 3   |
| MUL      | r1    | imm4  |       | r1 = r1 * imm4                 | nz    |           |        |          | 6   |
| DIV      | r1    | r2    | r3    | r1 = r1 / r3; r2 = r1 % r3     | nz    |           |        |          | 3   |
| DIV      | r1    | r2    | imm4  | r1 = r1 / imm4; r2 = r1 % imm4 | nz    |           |        |          | 8   |
| MOV      | r1    | r2    |       | r1 = r2                        | nz    |           | MOV    | 0x04     | 3   |
| MOV      | r1    | imm4  |       | r1 = imm4                      | nz    |           | MOVI   | !        | 6   |
| MOV      | r1    | addr  |       | r1 = addr                      | nz    |           |        |          | 6   |
| LOAD     | r1    | imm4  |       | r1 = *imm4                     | nz    |           |        |          | 6   |
| LOAD     | r1    | addr  |       | r1 = *addr                     | nz    |           |        |          | 6   |
| LOAD     | r1    | r2    | addr  | r1 = *(r2 + addr)              | nz    |           |        |          | 7   |
| LOAD     | r1    | r2    | imm4  | r1 = *(r2 + imm4)              | nz    |           |        |          | 7   |
| LOAD     | r1    | r2    | r3    | r1 = *(r2 + r3)                | nz    |           |        |          | 4   |
| STORE    | r1    | imm4  |       | *imm4 = r1                     |       |           | STI    |          | 6   |
| STORE    | r1    | addr  |       | *addr = r1                     |       |           | STI    |          | 6   |
| JL       | imm1  |       |       | pc = pc + imm1                 |       |           | JL     |          | 2   |
| JLEQ     | imm1  |       |       | pc = pc + imm1                 |       | z         | JLEQ   |          | 2   |
| JLNE     | imm1  |       |       | pc = pc + imm1                 |       | !z        | JLNE   |          | 2   |
| JLLT     | imm1  |       |       | pc = pc + imm1                 |       | !z & n    | JLLT   |          | 2   |
| JLGT     | imm1  |       |       | pc = pc + imm1                 |       | !z & !n   | JLGT   |          | 2   |
| JLLE     | imm1  |       |       | pc = pc + imm1                 |       | z \| n    | JLLE   |          | 2   |
| JLGE     | imm1  |       |       | pc = pc + imm1                 |       | z \| !n   | JLGE   |          | 2   |
| J        | addr  |       |       | pc = cs + addr                 |       |           | JR     | 0x0e     | 5   |
| J        | imm4  |       |       | pc = cs + imm4                 |       |           | JR     | 0x0e     | 5   |
| JEQ      | addr  |       |       | pc = cs + addr                 |       | z         | JREQ   | 0x0c     | 5   |
| JEQ      | imm4  |       |       | pc = cs + imm4                 |       | z         | JREQ   | ! 0x0c   | 5   |
| JNE      | addr  |       |       | pc = cs + addr                 |       | !z        | JRNE   | 0x0d     | 5   |
| JNE      | imm4  |       |       | pc = cs + imm4                 |       | !z        | JRNE   | ! 0x0d   | 5   |
| JLT      | addr  |       |       | pc = cs + addr                 |       | !z & n    | JRLT   |          | 5   |
| JLT      | imm4  |       |       | pc = cs + imm4                 |       | !z & n    | JRLT   |          | 5   |
| JGT      | addr  |       |       | pc = cs + addr                 |       | !z & !n   | JRGT   |          | 5   |
| JGT      | imm4  |       |       | pc = cs + imm4                 |       | !z & !n   | JRGT   |          | 5   |
| JLE      | addr  |       |       | pc = cs + addr                 |       | z \| n    | JRLE   |          | 5   |
| JLE      | imm4  |       |       | pc = cs + imm4                 |       | z \| n    | JRLE   |          | 5   |
| JGE      | addr  |       |       | pc = cs + addr                 |       | z \| !n   | JRGE   |          | 5   |
| JGE      | imm4  |       |       | pc = cs + imm4                 |       | z \| !n   | JRGE   |          | 5   |
| JA       | r1    | r2    |       | pc = r1 + r2                   |       |           | JA     | 0x0b     | 3   |
| JAEQ     | r1    | r2    |       | pc = r1 + r2                   |       | z         | JAEQ   |          | 3   |
| JANE     | r1    | r2    |       | pc = r1 + r2                   |       | !z        | JANE   |          | 3   |
| JALT     | r1    | r2    |       | pc = r1 + r2                   |       | !z & n    | JALT   |          | 3   |
| JAGT     | r1    | r2    |       | pc = r1 + r2                   |       | !z & !n   | JAGT   |          | 3   |
| JALE     | r1    | r2    |       | pc = r1 + r2                   |       | z \| n    | JALE   |          | 3   |
| JAGE     | r1    | r2    |       | pc = r1 + r2                   |       | z \| !n   | JAGE   |          | 3   |
| CMP      | r1    | r2    |       | z = r1 == r2; n = r1 < r2      | nz    |           | CMP    | 0x06     | 3   |
| CMP      | r1    | imm1  |       | z = r1 == imm1; n = r1 < imm1  | nz    |           |        |          | 2   |
| INC      | r1    |       |       | r1 = r1 + 1                    | nz    |           | INC    | 0x07     | 1   |
| DEC      | r1    |       |       | r1 = r1 - 1                    | nz    |           | DEC    | 0x08     | 1   |
| CALL     |       |       |       |                                |       |           |        |          |     |
| RET      |       |       |       |                                |       |           |        |          |     |
| PUSH     | r1    |       |       |                                |       |           | PUSH   | 0x09     | 2   |
| POP      | r1    |       |       |                                | nz    |           | PUSH   | 0x0a     | 2   |