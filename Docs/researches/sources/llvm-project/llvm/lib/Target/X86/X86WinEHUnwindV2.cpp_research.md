# Research: sources/llvm-project/llvm/lib/Target/X86/X86WinEHUnwindV2.cpp

Source group: `group-006636-19a902a14fa4`
Grouped report: `Docs/researches/groups/group-006636-19a902a14fa4_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86WinEHUnwindV2.cpp`
Implements machine-level analysis and pseudo-instruction emission for Windows x64 Unwind v2 metadata. It decides whether a function/funclet satisfies unwind-v2 structural rules, then inserts `SEH_UnwindVersion`, `SEH_UnwindV2Start`, and optional `SEH_SplitChainedAtEndOfBlock` markers for MC emission.

`runAnalysisOnFuncOrFunclet` is the key validator. It tracks a simplified state machine over prolog/epilog pseudo-instructions, approximates prolog unwind-code count and overall instruction count, records epilog start points, and rejects patterns that violate unwind-v2 constraints such as mismatched push/pop order, missing stack deallocation, or unexpected instructions in/after epilogs. `runX86WinEHUnwindV2` applies module-configured or forced mode, analyzes each funclet slice, and inserts split markers when distance or unwind-code thresholds are exceeded.

Dependencies include X86 SEH pseudos, `TargetFrameLowering::hasFP`, `MachineFunctionPass`, module-level `WinX64EHUnwindV2Mode`, and `Statistic`/`cl::opt` instrumentation. Integration role: it prepares machine code for downstream MC unwind-info generation rather than emitting final xdata itself.

Risks/study notes: the split heuristic uses approximate machine-instruction counts as a proxy for byte distance to the 4KB epilog limit, so it trades exactness for simplicity. In `Required` mode, incompatibilities become fatal internal errors rather than silent fallback.
