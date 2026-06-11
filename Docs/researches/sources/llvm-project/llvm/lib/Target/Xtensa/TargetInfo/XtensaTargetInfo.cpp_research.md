# Research: sources/llvm-project/llvm/lib/Target/Xtensa/TargetInfo/XtensaTargetInfo.cpp

Source group: `group-006637-3203cf84a21b`
Grouped report: `Docs/researches/groups/group-006637-3203cf84a21b_research.md`

## `sources/llvm-project/llvm/lib/Target/Xtensa/TargetInfo/XtensaTargetInfo.cpp`
Defines the singleton `Target` object accessor and registers the Xtensa triple with LLVM. `LLVMInitializeXtensaTargetInfo` binds `Triple::xtensa` to the target name `"xtensa"` and display string `"Xtensa 32"`. It depends only on `TargetRegistry` and the small header declaration. Study note: this file is intentionally tiny because it only establishes target identity.
