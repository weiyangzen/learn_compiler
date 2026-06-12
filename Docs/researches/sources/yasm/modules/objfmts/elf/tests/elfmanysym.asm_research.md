# Research: sources/yasm/modules/objfmts/elf/tests/elfmanysym.asm

## Purpose
This assembly fixture exercises ELF object-format handling for `elfmanysym.asm`. It is intentionally small and declarative, using assembler directives and relocation expressions to force specific symbol, section, or relocation records in generated objects.

## Important APIs/Data Structures
Important source-level constructs include sections no explicit section directives; exported symbols `global ppc_effective_to_physical_code, ppc_effective_to_physical_data`, `global ppc_write_effective_byte_asm`, `global ppc_write_effective_half_asm`, `global ppc_write_effective_word_asm`, `global ppc_write_effective_dword_asm`, `global ppc_write_effective_qword_asm`, `global ppc_write_effective_qword_sse_asm`, `global ppc_read_effective_byte_asm`, and 4 more; external/common declarations `extern gCPU, gJITC, gMemory, gMemorySize,`, `extern jitc_error, ppc_isi_exception_asm, ppc_dsi_exception_asm`, `extern jitcDestroyAndFreeClientPage`, `extern io_mem_read_glue`, `extern io_mem_write_glue`, `extern io_mem_read64_glue`, `extern io_mem_write64_glue`, `extern io_mem_read128_glue`, and 3 more; labels `dummy`, `gpr`, `fpr`, `cr`, `fpscr`, `xer`, `xer_ca`, `lr`, and 4 more. Relocation-sensitive operands include no explicit special relocation operands.

## Control Flow
Assembly is linear: directives establish mode and sections, labels bind offsets, data/instruction directives create bytecode, and object-format-specific annotations are resolved during assembly into symbol table entries, relocations, and section metadata.

## Dependencies
Depends on the Yasm assembler, the selected ELF object-format backend, and the parser syntax implied by the containing test directory (NASM by default, GAS where `-p gas` harnesses are used). Expected `.hex` files named beside the fixture provide byte-level comparison data when listed in Makefile fragments.

## Integration Points
Integrated through nearby test scripts and Makefile fragments under `sources/yasm/modules/objfmts/elf/tests`. The fixture output is normally produced by `out_test.sh` with the object-format flags declared by that directory.

## Risks
Changes to expression simplification, symbol visibility/type parsing, section attribute handling, or relocation selection can change this fixture output even when instruction bytes look unchanged.

## Test/Build Signals
The primary signal is successful assembly and stable object bytes/relocation records against the companion expected output in the test suite; negative fixtures signal success by producing the expected diagnostic.
