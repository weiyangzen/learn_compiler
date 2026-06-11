# Research: sources/llvm-project/llvm/test/MC/X86/avx512vpopcntdq-64-att.s

Source group: `group-006982-e1f71711d91e`
Grouped report: `Docs/researches/groups/group-006982-e1f71711d91e_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx512vpopcntdq-64-att.s`
- Purpose: encoding test for 64-bit-target AVX-512 `vpopcntd`/`vpopcntq` in AT&T syntax.
- Important configuration: covers ZMM forms, mask merge and zeroing (`{%k6}`, `{z}`), broadcast scalar memory (`{1to8}`, `{1to16}`), and displacement boundaries.
- Dependencies/integration: relies on EVEX mask/zeroing bits, scalar-broadcast encoding, high-register support, and compressed displacement rules.
- Integration role: strong regression coverage for a unary instruction family that still uses a large EVEX feature surface.
- Risks/study notes: the boundary cases around `4064/4096` and `508/512` show where compressed displacement stops fitting and full displacements begin.
