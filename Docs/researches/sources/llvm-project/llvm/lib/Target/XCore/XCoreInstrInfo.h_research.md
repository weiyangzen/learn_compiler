# Research: sources/llvm-project/llvm/lib/Target/XCore/XCoreInstrInfo.h

Source group: `group-006637-3203cf84a21b`
Grouped report: `Docs/researches/groups/group-006637-3203cf84a21b_research.md`

## `sources/llvm-project/llvm/lib/Target/XCore/XCoreInstrInfo.h`
Declares the XCore instruction-info class and its backend-facing API surface. The key members are the embedded `XCoreRegisterInfo RI`, overrides for stack-slot detection, branch manipulation, copy/spill/reload hooks, and the XCore-specific `loadImmediate` helper. It depends on `TargetInstrInfo`, generated instruction metadata from `XCoreGenInstrInfo.inc`, and `XCoreRegisterInfo`; `XCoreSubtarget` constructs and exposes this object to the rest of codegen. Study note: this header shows the exact contracts XCore chooses to specialize rather than relying on generic LLVM defaults.
