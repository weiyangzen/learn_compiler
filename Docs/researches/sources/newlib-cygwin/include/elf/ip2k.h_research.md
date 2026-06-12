# Research: sources/newlib-cygwin/include/elf/ip2k.h

## Purpose
Defines IP2K ELF relocations plus address-space discriminator constants for instruction, data, and memory-mapped stack regions.

## Important APIs/Data Structures
Exports `elf_ip2k_reloc_type`, including absolute 16/32-bit relocations, function-register and bank relocations, CJP address relocation, page and low/high data/instruction byte relocations, PC skip, text, frame offset, and extended data forms. It also defines `IP2K_DATA_MASK`, `IP2K_DATA_VALUE`, `IP2K_INSN_MASK`, `IP2K_INSN_VALUE`, `IP2K_STACK_VALUE`, and `IP2K_STACK_SIZE`.

## Control Flow
No runtime control flow exists. Address classification is expressed as mask/value macros for consumers to apply.

## Dependencies
Includes `elf/reloc-macros.h`.

## Integration Points
Assembler, linker scripts, and BFD target code use relocation numbers and memory discriminator values to distinguish Harvard-style data and instruction spaces.

## Risks
Incorrect address-space tagging can classify code as data or the reverse. Comments mention possible future mask tightening, so consumers should use the macros rather than baking assumptions elsewhere.

## Test/Build Signals
Signals include IP2K target builds, relocation-name decoding, linker-script compatibility, and tests that verify instruction/data address discrimination and stack-region constants.
