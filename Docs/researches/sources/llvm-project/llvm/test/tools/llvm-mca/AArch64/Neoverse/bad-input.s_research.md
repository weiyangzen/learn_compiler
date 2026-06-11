# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Neoverse/bad-input.s

Source group: `group-007054-85d80590435a`
Grouped report: `Docs/researches/groups/group-007054-85d80590435a_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Neoverse/bad-input.s`
- Purpose: negative CLI test for `llvm-mca` parse-failure handling on Neoverse/AArch64 input.
- Important symbols/config: multiple `RUN:` lines execute `not llvm-mca` with different `-skip-unsupported-instructions` modes: default, `none`, `lack-sched`, `parse-failure`, and `any`. The input body is intentionally non-assembly text.
- Dependencies: depends on `llvm-mca` diagnostics, shell stderr redirection (`2>&1`), and `FileCheck` prefixes `CHECK-ALL`, `CHECK`, and `CHECK-SKIP`.
- Integration role: guards tool behavior rather than scheduling. The key contract is that parse errors must not produce a bogus performance summary; `CHECK-ALL-NOT: Total Cycles:` enforces that. It also checks the mode-specific user-facing error text.
- Risks: diagnostic wording is part of the test surface, so message edits will break it. The comment notes this is “generic” but some builders may not have a native `llvm-mca`, which hints at environment sensitivity outside the file itself.
- Study notes: the split between `CHECK` and `CHECK-SKIP` is the core behavior. Without parse-failure skipping, the tool must explain how to drop bad lines; with `parse-failure` or `any`, the bad line is discarded and the failure changes to “no assembly instructions found.”
