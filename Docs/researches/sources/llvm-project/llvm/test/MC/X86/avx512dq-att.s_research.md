# Research: sources/llvm-project/llvm/test/MC/X86/avx512dq-att.s

Source group: `group-006976-2a0d96ea7cef`
Grouped report: `Docs/researches/groups/group-006976-2a0d96ea7cef_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx512dq-att.s`
- Purpose: very broad AVX-512DQ AT&T syntax encoding suite for full-width operations and related scalar/extract/insert/mask instructions. It is effectively a regression catalog for many EVEX forms under one feature group.
- Important symbols/configuration: same `llvm-mc`/`FileCheck` harness. Major instruction groups visible here include:
  - Arithmetic/logic: `vpmullq`, `vandpd`, `vandps`, `vandnpd`, `vandnps`, `vorpd`, `vorps`, `vxorpd`, `vxorps`
  - Mask ops: `kandb`, `kandnb`, `korb`, `kxnorb`, `kxorb`, `knotb`, `kmovb`, `ktestb`, `ktestw`, `kortestb`, `kaddb`, `kaddw`
  - Range/reduce: `vrange*`, `vreduce*`, scalar and vector, with `{sae}`
  - Conversions: many `vcvt*` forms between `pd/ps/qq/uqq`, including rounding controls like `{rn-sae}`, `{ru-sae}`, `{rd-sae}`, `{rz-sae}`
  - Data movement/shuffles: `vinsert*`, `vextract*`, `vpinsr*`, `vpextr*`, broadcast families, and `vfpclass*` including `*z` aliases
- Dependencies: LLVM X86 MC encoder/parser/printer, EVEX rounding-control support, mask-register encoding, alias canonicalization, and `FileCheck`.
- Integration role: this file ties together a large cross-section of ABI- and tooling-relevant operand classes: vector-vector, vector-memory, scalar memory, immediates, GPR/vector crossings, mask destinations, broadcast addressing, and extended registers (`r13d`, `r8`, high `zmm`). It heavily stresses compressed-displacement rules at multiple tuple sizes, for example `508/512`, `1016/1024`, `2032/2048`, `4064/4096`, and `8128/8192`.
- Risks: the size and repetition make maintenance expensive and make silent expectation mistakes easier to introduce. These checks validate exact printed text and bytes, so benign printer canonicalization changes can cause widespread churn. Coverage is broad but still does not prove decoder symmetry or execution semantics.
- Study notes: this is a strong reference for EVEX encoding patterns. In particular, it shows how tuple type drives displacement scaling, how `{sae}` and rounding modes reuse EVEX control bits, how alias spellings like `vfpclasspdz` print canonically as `vfpclasspd`, and how insert/extract instructions combine immediates with memory/GPR/vector operand classes.
