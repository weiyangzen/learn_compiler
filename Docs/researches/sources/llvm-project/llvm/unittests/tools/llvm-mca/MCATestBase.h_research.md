# Research: sources/llvm-project/llvm/unittests/tools/llvm-mca/MCATestBase.h

Source group: `group-007272-7beead384e4c`
Grouped report: `Docs/researches/groups/group-007272-7beead384e4c_research.md`

## `sources/llvm-project/llvm/unittests/tools/llvm-mca/MCATestBase.h`
- Declares the MCA fixture contract: target selection, optional `MCTargetOptions`, owned MC components, and `runBaselineMCA`.
- Important configuration inputs are `Triple`, `CPUName`, and `MAttr`, supplied by subclasses.
- Study note: subclasses are expected to handle target-specific global initialization themselves; this header defines the reusable structure, not the initialization policy.
