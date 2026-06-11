# Research: sources/llvm-project/llvm/test/MC/Mips/crc/module-nocrc.s

Source group: `group-006919-94d5407765a3`
Grouped report: `Docs/researches/groups/group-006919-94d5407765a3_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/crc/module-nocrc.s`
Purpose: verifies `.module nocrc` clears the CRC ASE flag even if command-line `-mattr=+crc` enabled it. Important symbols/configuration: asm should print `.module nocrc`, and `MIPS.abiflags` must show no CRC ASE bit. Integration role: covers directive precedence over command-line feature state; risk is sticky feature bits in emitted metadata.
