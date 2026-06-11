# Research: sources/llvm-project/llvm/test/MC/X86/avx512fp16-complex-fma.s

Source group: `group-006978-d6541a5883ae`
Grouped report: `Docs/researches/groups/group-006978-d6541a5883ae_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx512fp16-complex-fma.s`
- Purpose: diagnostic regression test for full-width/scalar AVX-512FP16 complex-FMA instructions when the destination register aliases a source register. The assembler output is checked on stdout, and the warning text is checked on stderr.
- Important symbols: the repeated diagnostic string is `warning: Destination register should be distinct from source registers`. Tested mnemonics are `vfcmaddcph`, `vfcmaddcsh`, `vfcmulcph`, `vfcmulcsh`, `vfmaddcph`, `vfmaddcsh`, `vfmulcph`, and `vfmulcsh`.
- Coverage details: includes register forms, `{rn-sae}`/`{rz-sae}` decorators, writemask and zeroing forms, large indexed memory operands, RIP-relative/broadcast operands, and compressed-displacement edge cases. The point is not encoding bytes but warning emission across legal syntactic variants.
- Dependencies/integration: depends on `llvm-mc` semantic validation, not just parsing/encoding. This file’s role is to pin a backend policy that aliasing here is warned about rather than rejected.
- Risks: it only proves warning presence for aliasing cases visible here; it does not check exact warning count beyond `FileCheck` sequencing, and it does not validate non-aliasing silence. Any future diagnostic wording change will break many lines.
- Study notes: read this alongside `avx512fp16-att.s`; together they define the boundary between accepted FP16 forms and accepted-but-warned complex-FMA aliasing.
