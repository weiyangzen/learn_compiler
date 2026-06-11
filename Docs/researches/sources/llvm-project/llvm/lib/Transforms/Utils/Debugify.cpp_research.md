# Research: sources/llvm-project/llvm/lib/Transforms/Utils/Debugify.cpp

Source group: `group-006688-74210b2df8a4`
Grouped report: `Docs/researches/groups/group-006688-74210b2df8a4_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/Debugify.cpp`
- Purpose: injects synthetic debug info (`-debugify`) or records/checks original debug info preservation, with support for legacy PM, new PM, and pass instrumentation.
- Important symbols: `applyDebugifyMetadata`, `collectDebugInfoMetadata`, `checkDebugInfoMetadata`, `stripDebugifyMetadata`, `NewPMDebugifyPass`, `NewPMCheckDebugifyPass`, `DebugifyEachInstrumentation`, legacy `Debugify*Pass`/`CheckDebugify*Pass`.
- Key configuration: CLI flags `debugify-atoms`, `debugify-quiet`, `debugify-func-limit`, `debugify-level`. Compile-time feature gates affect origin tracking / coverage behavior. Synthetic mode stamps lines and variables; original mode snapshots/restores metadata accounting.
- Dependencies: very broad debug stack usage: `DIBuilder`, `DILocation`, debug records, JSON reporting, pass instrumentation hooks, module flags, and optional symbolization of tracked debug-origin stacks.
- Integration role: essential testing/validation infrastructure for optimizer debug-info preservation, both standalone and wrapped around every pass.
- Risks: this file mixes multiple modes and PMs, so control flow is dense. Synthetic debug info intentionally fabricates metadata; misuse outside testing would be wrong. Original-debug verification is approximate in places and skips some categories (for example complex expressions/fragments are only partially diagnosed).
- Study notes: separate the two use cases mentally. Synthetic mode = generate/check/strip against `llvm.debugify`. Original mode = snapshot before a pass, compare after, optionally emit JSON bug reports. The file also contains helpful utilities like `findTerminatingInstruction()` for musttail/deopt-aware placement.
