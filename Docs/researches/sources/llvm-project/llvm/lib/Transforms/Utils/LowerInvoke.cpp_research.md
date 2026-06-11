# Research: sources/llvm-project/llvm/lib/Transforms/Utils/LowerInvoke.cpp

Source group: `group-006693-d69862c51cf6`
Grouped report: `Docs/researches/groups/group-006693-d69862c51cf6_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/LowerInvoke.cpp`
Purpose: converts `invoke` to `call` plus direct branch, for targets/pipelines that do not support unwind edges.

Important symbols/configuration:
- `runImpl` scans terminators, replaces each `InvokeInst` with a `CallInst` carrying over function type, callee, operand bundles, calling convention, attributes, and debug loc.
- Inserts unconditional branch to normal dest, removes predecessor from unwind dest, erases the invoke, and updates `NumInvokes`.
- Exposes legacy pass ID `LowerInvokePassID` and a new-PM pass.

Dependencies:
- Pure IR rewrite; no analysis dependencies declared in the new PM wrapper.

Integration role:
- Prepares IR for unwindless backends or simplified codegen pipelines.

Risks:
- Exception semantics are discarded completely; unwind destinations become dead code only if later CFG cleanup runs.
- Any consumers expecting EH structure after this pass will break.

Study notes:
- The important detail is preservation of call attributes/bundles/debug info while deleting the exceptional edge.
