# Research: sources/llvm-project/llvm/test/MC/AArch64/arm64-leaf-compact-unwind.s

Source group: `group-006744-39a9a56cdbbc`
Grouped report: `Docs/researches/groups/group-006744-39a9a56cdbbc_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/arm64-leaf-compact-unwind.s`
- Purpose: tests Mach-O compact unwind emission for several leaf/noncanonical ARM64 functions when noncanonical compact unwind generation is enabled.
- Important symbols/configuration: `RUN` uses `-emit-compact-unwind-non-canonical=true`; functions `_foo1`..`_foo4` vary from frameless leaf to large stack, callee-saved spills, and GOT/LOH usage. `.cfi_*` directives define unwind state; `_bar` is a common symbol.
- Dependencies/integration role: integrates MC assembly, CFI interpretation, compact unwind encoder, and LOH parsing in one object-level test.
- Risks: encoding values (`0x02000000`, `0x02009000`, etc.) are opaque and easy to break if unwind heuristics change; not a semantic execution test.
- Study notes: valuable as real-ish examples of what frame shapes still qualify for compact unwind and how saved-register sets map into compact encodings.
