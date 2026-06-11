# Research: sources/llvm-project/llvm/tools/llubi/lib/CMakeLists.txt

Source group: `group-007197-769ccc9c4249`
Grouped report: `Docs/researches/groups/group-007197-769ccc9c4249_research.md`

## `sources/llvm-project/llvm/tools/llubi/lib/CMakeLists.txt`
Defines the `LLVMUBAwareInterpreter` static library from `Context`, `ExecutorBase`, `Interpreter`, `Library`, and `Value`. The link surface is intentionally small (`Analysis`, `Core`, `Support`), so the subsystem sits close to LLVM IR semantics rather than backend machinery. Study note: file split cleanly separates state model, execution engine, libcalls, and value representation.
