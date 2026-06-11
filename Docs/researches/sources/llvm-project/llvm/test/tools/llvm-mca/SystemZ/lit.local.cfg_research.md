# Research: sources/llvm-project/llvm/test/tools/llvm-mca/SystemZ/lit.local.cfg

Source group: `group-007081-7bc3f879c44e`
Grouped report: `Docs/researches/groups/group-007081-7bc3f879c44e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/SystemZ/lit.local.cfg`
- Purpose: local Lit gate for SystemZ `llvm-mca` tests.
- Important symbols/config: `if not "SystemZ" in config.root.targets: config.unsupported = True`.
- Dependencies: Lit test configuration object `config`, specifically `config.root.targets`.
- Integration role: prevents this directory from running on builds without the SystemZ backend.
- Risks: minimal; logic is simple, but it silently skips coverage when the target is absent.
- Study notes: this is directory-scoped infrastructure, not an `llvm-mca` behavior test.
