# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Apple/darwin-subsections-via-symbols.s

Source group: `group-007009-73c5cdd2ea5a`
Grouped report: `Docs/researches/groups/group-007009-73c5cdd2ea5a_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Apple/darwin-subsections-via-symbols.s`
Purpose: minimal `llvm-mca` regression test for Darwin/AArch64 parsing with `.subsections_via_symbols` enabled. It checks that `llvm-mca` can accept a Mach-O-flavored assembly file targeting `arm64-apple-macos` and an Apple CPU model (`apple-m4`) without choking on the directive.

Important symbols/configuration: the `RUN:` line drives `llvm-mca -mtriple=arm64-apple-macos -mcpu=apple-m4 -iterations=1`; `.text` selects code section; `.subsections_via_symbols` is the key Darwin-specific directive; `_foo` is a global symbol containing a single `ret`.

Dependencies: depends on `llvm-mca` accepting AArch64 Mach-O syntax and Apple CPU scheduling data for `apple-m4`. No `FileCheck` means success is “tool runs without error,” not metric validation.

Integration role: acts as a parser/acceptance test in the Apple-specific AArch64 `llvm-mca` suite, guarding compatibility with object-file/assembler directives that come from Darwin toolchains rather than generic ELF tests.

Risks: very narrow coverage; it does not verify emitted timeline/statistics, only non-failure. If `.subsections_via_symbols` handling regresses semantically but still parses, this test will miss it.

Study notes: useful as a sentinel for frontend parsing boundaries in `llvm-mca`; the leading underscore on `_foo` matches Mach-O symbol conventions.
