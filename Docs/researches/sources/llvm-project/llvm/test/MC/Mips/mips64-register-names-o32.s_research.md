# Research: sources/llvm-project/llvm/test/MC/Mips/mips64-register-names-o32.s

Source group: `group-006927-86d24ce29060`
Grouped report: `Docs/researches/groups/group-006927-86d24ce29060_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips64-register-names-o32.s`
Purpose: verifies O32 register-name mapping on a MIPS64 target.
Important symbols/configuration: `llvm-mc ... -target-abi o32`; `.set noat`; uses `addiu` to make register numbers visible in encodings.
Dependencies/integration: validates ABI-dependent register alias tables, especially classic O32 `t0-t7`, `k0/k1`, `fp/s8`.
Risks: only positive coverage; no warning/error behavior.
Study notes: contrasts directly with the n32/n64 file: here `t0-t7` occupy 8-15 conventionally.
