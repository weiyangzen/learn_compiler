# Research: sources/llvm-project/llvm/tools/llvm-reduce/CMakeLists.txt

Source group: `group-007215-a9f07bad0efa`
Grouped report: `Docs/researches/groups/group-007215-a9f07bad0efa_research.md`

## `sources/llvm-project/llvm/tools/llvm-reduce/CMakeLists.txt`
- Purpose: build definition for `llvm-reduce`.
- Key symbols/config: links a broad LLVM stack spanning IR, codegen, MIR parsing, passes, MC, and target support; builds the main driver plus many `deltas/*.cpp`; depends on `intrinsics_gen`.
- Integration, risks, study notes: the component list makes clear that `llvm-reduce` supports both IR and MIR reduction workflows, not just textual IR shrinking.
