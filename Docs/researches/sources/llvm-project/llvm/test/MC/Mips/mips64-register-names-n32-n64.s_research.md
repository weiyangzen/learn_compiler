# Research: sources/llvm-project/llvm/test/MC/Mips/mips64-register-names-n32-n64.s

Source group: `group-006927-86d24ce29060`
Grouped report: `Docs/researches/groups/group-006927-86d24ce29060_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips64-register-names-n32-n64.s`
Purpose: verifies GPR name-to-number mapping for n32/n64 ABIs, including compatibility aliases and warnings.
Important symbols/configuration: runs `llvm-mc` twice, default and `-target-abi n32`; `.set noat`; `daddiu` encoding second byte identifies source register number. `WARNING` checks validate diagnostics for `$t4-$t7`.
Dependencies/integration: touches ABI-specific register-name tables and diagnostic suggestions (`Did you mean $t0?` etc.).
Risks: line-number-based warning checks are fragile if lines move; assumes current warning wording.
Study notes: key nuance is that `t0-t3` map to registers 12-15 in n32/n64, while `t4-t7` are accepted only with warnings as O32-only names.
