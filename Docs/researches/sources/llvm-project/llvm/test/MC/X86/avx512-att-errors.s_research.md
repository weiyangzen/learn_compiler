# Research: sources/llvm-project/llvm/test/MC/X86/avx512-att-errors.s

Source group: `group-006973-211f99829ee4`
Grouped report: `Docs/researches/groups/group-006973-211f99829ee4_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx512-att-errors.s`
Purpose: negative MC test for AVX-512 AT&T syntax diagnostics. The `RUN` line expects `llvm-mc` to fail and pipes stderr through `FileCheck` with `ERR` prefixes.

Important symbols/configuration: each malformed instruction is paired with an expected diagnostic string. Covered failure modes include illegal write-mask `%k0`, misplaced `{rn-sae}` vs required `{z}`, missing opmask before `{rn-sae}`, malformed brace syntax (`{{sae}`), and invalid mnemonics (`vpmuld`, `maskmov`, `cmpeqsh`). One conversion form, `cvtsd2sil {rn-sae}, %xmm1, %eax`, is explicitly expected to be rejected as an invalid operand combination.

Dependencies/integration role: this file checks parser and diagnostic quality rather than encoding. It is important because assembler regressions are often silent unless error text and validation points remain stable.

Risks: error tests are brittle to wording changes; even diagnostic improvements can break them. Coverage is narrow and spot-check based, so it will not catch every malformed EVEX modifier combination. The file also mixes true mnemonic errors with operand-grammar errors, so failures may need careful triage.

Study notes: this is a good map of parser invariants: `%k0` cannot be a writemask, `{z}` must appear in the right position, `{rn-sae}` is not a standalone substitute for a mask clause, and brace parsing is intentionally strict.
