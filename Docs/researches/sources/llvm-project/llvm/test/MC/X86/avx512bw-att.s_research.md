# Research: sources/llvm-project/llvm/test/MC/X86/avx512bw-att.s

Source group: `group-006975-fd36f03c48ac`
Grouped report: `Docs/researches/groups/group-006975-fd36f03c48ac_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx512bw-att.s`
- Purpose: AT&T syntax coverage for a narrower AVX-512BW subset centered on blend/test/mask-conversion instructions.
- Key coverage: `vpblendmb`, `vpblendmw`, `vptestmb/w`, `vptestnmb/w`, `vpmovb2m`, `vpmovw2m`, `vpmovm2b`, `vpmovm2w`.
- Important configuration: `x86_64-unknown-unknown --show-encoding`; includes masking and zeroing where applicable plus displacement boundary cases.
- Notable behavior: explicitly checks operand-order normalization by accepting `{z} {%k5}` and expecting canonical print order `{%k5} {z}`.
- Integration role: focused regression for mask/vector interaction semantics inside AVX-512BW, complementing the much broader `avx512bw-64-att.s`.
- Risks/study notes: high signal for parser/printer normalization and mask-destination behavior; lower instruction breadth than the 64-bit mega-test but cleaner for targeted debugging.
