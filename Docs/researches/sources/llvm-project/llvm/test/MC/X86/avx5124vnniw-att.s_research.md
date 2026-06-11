# Research: sources/llvm-project/llvm/test/MC/X86/avx5124vnniw-att.s

Source group: `group-006975-fd36f03c48ac`
Grouped report: `Docs/researches/groups/group-006975-fd36f03c48ac_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx5124vnniw-att.s`
- Purpose: validates AVX-512 4VNNIW AT&T syntax assembly for pairwise dot-product word ops.
- Key coverage: `vp4dpwssd` and `vp4dpwssds`, each in unmasked, masked, and masked-zeroing forms.
- Important configuration: single `llvm-mc` pipe into `FileCheck` on `x86_64-unknown-unknown`.
- Dependencies: relies on X86 MC EVEX encoder/printer and FileCheck exact byte matching.
- Integration role: small focused regression file ensuring these rare opcodes stay wired into assembler emission.
- Risks/study notes: narrower than the 4FMAPS test because it does not probe diagnostics or non-canonical register-group inputs.
