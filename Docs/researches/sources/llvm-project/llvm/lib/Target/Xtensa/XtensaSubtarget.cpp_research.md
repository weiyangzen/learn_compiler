# Research: sources/llvm-project/llvm/lib/Target/Xtensa/XtensaSubtarget.cpp

Source group: `group-006639-bd99137d588a`
Grouped report: `Docs/researches/groups/group-006639-bd99137d588a_research.md`

## `sources/llvm-project/llvm/lib/Target/Xtensa/XtensaSubtarget.cpp`
- Implements Xtensa subtarget initialization: chooses default CPU `"generic"`, parses feature strings with generated `ParseSubtargetFeatures`, and constructs core per-subtarget components (`InstrInfo`, lowering, frame lowering).
- Integration point is `TargetSubtargetInfo` for per-function codegen state; the visible risk is that `TSInfo` is initialized as `std::make_unique<SelectionDAGTargetInfo>()` rather than `XtensaSelectionDAGInfo`, so any Xtensa SDNode-specific target info declared elsewhere is currently not used here.
