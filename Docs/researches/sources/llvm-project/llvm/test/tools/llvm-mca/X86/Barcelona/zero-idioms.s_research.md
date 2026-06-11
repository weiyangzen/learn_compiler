# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/zero-idioms.s

Source group: `group-007089-7b73f6ff8bcc`
Grouped report: `Docs/researches/groups/group-007089-7b73f6ff8bcc_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/zero-idioms.s`
- Purpose: verifies zero-idiom and dependency-breaking recognition, especially contrasting MMX forms that keep latency/dependencies with XMM forms that collapse to zero-latency/cheap renames.
- Important configuration: `llvm-mca` runs once with `-timeline -register-file-stats -iterations=1`; checks cover instruction metrics, register-file mapping counts, resource pressure, detailed timeline, and wait-time summaries.
- Important symbols/data: classic GP zero idioms (`sub reg,reg`, `xor reg,reg`), packed compare/subtract self-ops, `andn*`, `pandn`, `xorps/xorpd`, and `pxor`. Visible results show zero latency for GP self-`sub/xor`, for many XMM self-ops (`pcmpgt*`, `psub*`, `xorps`, `pxor`), but not for MMX equivalents.
- Dependencies/integration: exercises rename/dependency-breaking logic in `llvm-mca`, not just raw scheduler tables. The register-file statistics are part of the contract: eliminated dependencies reduce mappings and queue waits in the model.
- Risks: easy to break if zero-idiom recognition rules change by opcode class or vector width; MMX/XMM asymmetry is subtle and could be unintentionally “normalized” by future refactors. The timeline expectations are especially brittle because they encode the absence of execution for dependency-broken forms.
- Study notes: this file is a compact reference for what the model treats as true dependency breakers versus merely ordinary ALU/vector ops. The XMM self-ops often retire with no execution wait, while MMX forms still consume execution resources.
