# Research: sources/yasm/modules/dbgfmts/codeview/tests/cv8-multi.asm

## Purpose
`cv8-multi.asm` is a CodeView 8 regression input for line-number generation when multiple source files, including macro include files, contribute instructions to the same code section.

## Important APIs/data structures
The test is assembly source rather than library code. It uses `_start`, a global symbol, two `%include "cv8-multi.mac"` directives, and simple x86 instructions. The important debug structure under test is the CodeView 8 line-number subsection layout described in `cv8.txt`.

## Control flow
Assembly begins at `_start`, declares the label global, includes a macro file, emits `mov eax, 42`, includes the macro file again, then emits `xor eax, eax` and `ret`. The include directives are intentionally interleaved with instructions in the same section so generated line records must remain ordered by section offset.

## Dependencies
The file depends on the preprocessor locating `cv8-multi.mac` in the test environment. It also depends on CodeView 8 debug generation being enabled by the relevant test harness outside this listed file set.

## Integration points
This test ties the assembler front end, preprocessor include tracking, line map, CodeView source-table generation, and `.debug$S` line subsection emission together. Its comments capture a historical bug: older Yasm output grouped line data per file per section, which confused Windows debug tooling.

## Risks
If line records are grouped by filename instead of emitted in increasing section-offset order, stepping through included source can fail in WinDbg or after linking. The small instruction stream means expected binary differences can be subtle; the useful assertion is debug metadata ordering, not program behavior.

## Test/build signals
A successful test should assemble this input with CodeView 8 debug output and produce a single line-number debug subsection per code section, with repeated source mappings as needed and offset/line pairs ordered by emitted instruction offset.
