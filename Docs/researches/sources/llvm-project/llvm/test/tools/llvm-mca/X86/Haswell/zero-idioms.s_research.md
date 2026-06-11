# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Haswell/zero-idioms.s

Source group: `group-007115-537eedb7bb65`
Grouped report: `Docs/researches/groups/group-007115-537eedb7bb65_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Haswell/zero-idioms.s`

Purpose: validates Haswell zero-idiom recognition and its limits, using one-iteration timeline plus register-file statistics. The top comment states the expected exceptions: 8/16-bit GPRs, MMX, and `ANDN` variants do not get renamer-based zeroing.

Important symbols/configuration: `RUN:` uses `-timeline -register-file-stats -iterations=1`. The instruction mix compares classic scalar zero idioms (`sub reg,reg`, `xor reg,reg`), SIMD compare/sub/xor idioms across MMX/XMM/YMM, and non-zero-idiom lookalikes such as `andnps/andnpd/pandn/vpandn`. The checks emphasize latency `0` for true renamer-zeroed cases, register mapping counts, port pressure, timeline, and wait statistics.

Dependencies/integration role: this is a behavioral regression for `llvm-mca`’s rename-stage optimization modeling on Haswell, not just raw scheduling tables. It also implicitly validates register-file accounting and timeline presentation.

Risks/study notes: the file is useful for understanding exactly where LLVM models zero idioms: XMM/YMM and 32/64-bit GPR self-xor/self-sub generally collapse to latency 0 and no port pressure, while MMX and `ANDN` stay real execution ops. The register-file stats (`26` mappings created, max `14`) are part of the contract, so changes in rename modeling can fail this test even if port data stays the same.
