# 8086 disassembler

Partial 8086 disassembler written in x86 assembly.

## Instructions

| Instruction | Machine code | Operands |
| --- | --- | --- |
| MOV | `1000 10dw mod reg r/m [shift]` | register <=> register/memory |
| MOV | `1000 11d0 mod 0sr r/m [shift]` | segment register <=> register/memory |
| MOV | `1010 000w adrjb adrvb` | accumulator <= memory |
| MOV | `1010 001w adrjb adrvb` | memory <= accumulator |
| MOV | `1011 wreg bojb [bovb]` | register <= operand |
| MOV | `1100 011w mod 000 r/m [shift] bojb [bovb]` | register/memory <= operand |
| MOVSB, MOVSW | `1010 010w` | |
| RCR | `1101 00vw mod 011 r/m [shift]` | register/memory, {1; CL} |
| NOT | `1111 011w mod 010 r/m [shift]` | register/memory |
| OUT | `1110 011w port` | port |
| OUT | `1110 111w` | |
| XLAT | `1101 0111` | |

### Key words

| Key word | Meaning |
| --- | --- |
| `bojb` | operand least significant byte |
| `[bovb]` | operand most significant byte, which is not mandatory |
| `[shift]` | shift, depends on the mod value, can be 1 or 2 bytes, or not exist at all |
| `d` | direction: 0 = r/m <- reg, 1 = reg <- r/m |
| `v` | push size: 0 = 1 bit, 1 = cl |
| `w` | operand size: 0 = 1 byte, 1 = 2 bytes |

## Run in DOSBox

Building needs `tasm.exe` and `tlink.exe` (Turbo Assembler) in the `dis` folder. They are not included.

```
cd dis
c.bat dis
dis.exe mano.com kodas.asm
```
