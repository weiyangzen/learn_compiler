# Research: sources/llvm-project/llvm/test/MC/AArch64/arm64_32-compact-unwind.s

Source group: `group-006745-d0abbcdc5857`
Grouped report: `Docs/researches/groups/group-006745-d0abbcdc5857_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/arm64_32-compact-unwind.s`
- Purpose: verifies compact unwind section layout for the `arm64_32` ILP32 target.
- Important symbols/config: uses `.cfi_startproc/.cfi_endproc` around a trivial `_test_compact_unwind` and inspects raw `__LD,__compact_unwind` bytes with `llvm-objdump -s`.
- Dependencies: AArch64_32 object writer, CFI-to-compact-unwind lowering, Mach-O section emission, and ILP32 pointer-size handling.
- Integration role: regression for ABI-sensitive unwind metadata encoding on the non-LP64 Apple ARM variant.
- Risks: raw byte checks are brittle and opaque; only the simplest no-frame function is covered.
- Study notes: the comment states the key invariant: address references in compact unwind become pointer-sized in ILP32 mode.
