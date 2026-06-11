# Research: sources/llvm-project/llvm/test/MC/SystemZ/insn-bad-zos-z196.s

Source group: `group-006945-e28199b0f853`
Grouped report: `Docs/researches/groups/group-006945-e28199b0f853_research.md`

## `sources/llvm-project/llvm/test/MC/SystemZ/insn-bad-zos-z196.s`
- **Purpose:** z/OS negative mnemonic-availability test for `z196`/`arch9`, covering older-generation absence of several conditional-load/store aliases.
- **Important configuration:** Again uses HLASM comments and `CHECK-COUNT-6` blocks to enforce exact counts of `invalid instruction`.
- **Key coverage:** Rejects `locr*`, `locgr*`, `loc*`, `locg*`, `stoc*`, `stocg*` alias families for suffixes `he`, `le`, `lh`, `nhe`, `nle`, `nlh`.
- **Dependencies:** z/OS-specific alias parsing and FileCheck.
- **Integration role:** Complements Linux tests by covering platform-specific mnemonic spellings that are not necessarily shared with GNU-style SystemZ assembly.
- **Risks:** Because all failures are `invalid instruction`, the test will not help diagnose finer-grained parser regressions once aliases become recognized.
- **Study notes:** This file is essentially a compatibility fence around z/OS mnemonic sugar, not instruction encoding behavior.
