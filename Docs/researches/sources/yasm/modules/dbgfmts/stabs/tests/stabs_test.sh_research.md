# Research: sources/yasm/modules/dbgfmts/stabs/tests/stabs_test.sh

## Purpose
This shell script drives the STABS debug-format regression test.

## Important APIs/Data Structures
It invokes `${srcdir}/out_test.sh` with test name `stabs_test`, directory `modules/dbgfmts/stabs/tests`, description `stabs dbgfmt`, assembler options `-f elf -g stabs`, and output suffix `.o`.

## Control Flow
The script delegates to the common output test helper and exits with the helper's return code.

## Dependencies
It depends on `srcdir`, `out_test.sh`, ELF object-format support, and the `stabs` debug module.

## Integration Points
It is registered in the local tests `Makefile.inc` and binds `stabs-elf.asm` to the expected `.hex` output.

## Risks
If the STABS module is not built, this script fails at assembler option handling. If object output changes for unrelated ELF reasons, this debug-format test may fail even when STABS logic is unchanged.

## Test/Build Signals
Success is a zero exit status from `out_test.sh`.
