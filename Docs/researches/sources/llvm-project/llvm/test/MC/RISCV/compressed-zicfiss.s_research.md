# Research: sources/llvm-project/llvm/test/MC/RISCV/compressed-zicfiss.s

Source group: `group-006934-b1ecbb3495dc`
Grouped report: `Docs/researches/groups/group-006934-b1ecbb3495dc_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/compressed-zicfiss.s`
Purpose: tests compressed shadow-stack related instructions associated with Zicfiss/Zcmop/Zimop feature gating and encodings.

Important symbols/configuration: runs on both `riscv32` and `riscv64`; positive paths use `+experimental-zicfiss,+zcmop` and separately `+zcmop,+zimop`; negative path omits required extensions. Instructions covered are `sspopchk`/`c.sspopchk` and `sspush`/`c.sspush`.

Dependencies/integration: depends on `llvm-mc`, `llvm-objdump`, and `FileCheck`; validates both assembly-time encoding and objdump rendering under multiple feature combinations.

Risks: the file intentionally encodes policy nuance from the spec discussion in comments: compressed forms require `Zcmop`, while uncompressed spellings require `Zimop`. If backend feature requirements change, this file will need coordinated updates.

Study notes: strong example of extension-gating tests that separate mnemonic aliasing from actual feature predicates; both register-name aliases (`x1`/`ra`, `x5`/`t0`) and prefixed compressed mnemonics are exercised.
