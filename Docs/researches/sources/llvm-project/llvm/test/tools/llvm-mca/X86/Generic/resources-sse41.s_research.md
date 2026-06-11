# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-sse41.s

Source group: `group-007111-aac5b65384cd`
Grouped report: `Docs/researches/groups/group-007111-aac5b65384cd_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-sse41.s`
- Purpose: verifies SSE4.1 scheduling/resource data in `llvm-mca`.
- Important coverage: blend family (`blend*`, `blendv*`, `pblend*`), dot products (`dppd/dpps`), insert/extract lane ops (`extractps`, `insertps`, `pextr*`, `pinsr*`), streaming load `movntdqa`, SAD/minpos and compare/min/max ops, sign/zero-extension expands (`pmovsx*`, `pmovzx*`), integer multiply (`pmuldq/pmulld`), `ptest`, and rounding ops (`round*`).
- Important visible details: many “lane manipulation” ops are cheap single-uop instructions, but `dpps`/`dppd` and `mpsadbw` are much heavier. Some printed forms expose implicit operands, e.g. `blendvpd` checks as three-operand form with `%xmm0` duplicated as mask/source.
- Dependencies/integration: uses the same x86-64 generic `llvm-mca` test harness; relies on asm canonicalization and scheduler tables agreeing with the printed golden output.
- Risks/study notes: printed canonical forms may not match the exact source syntax, so failures can come from printer changes rather than pure scheduling changes. Good file for studying how SSE4.1 introduced many extract/insert and widening instructions with distinct store/load behavior.
