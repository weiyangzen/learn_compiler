# Research: sources/llvm-project/llvm/tools/llubi/lib/Library.cpp

Source group: `group-007197-769ccc9c4249`
Grouped report: `Docs/researches/groups/group-007197-769ccc9c4249_research.md`

## `sources/llvm-project/llvm/tools/llubi/lib/Library.cpp`
Implements a small libcall shim for the interpreter: allocation (`malloc`/`calloc`/`new`), deallocation, `puts`, `printf`, and process-termination calls. Important pieces are `readStringFromMemory`, heap-object validation in `executeFree`, simple host-formatting logic in `executePrintf`, and `executeLibcall` dispatch from `LibFunc`; it depends on `TargetLibraryInfo` classification and reuses `ExecutorBase` for UB reporting/memory stores. Risks are deliberate incompleteness and host-leakage: supported libcalls are few, `printf` parsing is partial, type/ABI correctness is assumed by callers, and comments note missing family-mismatch checks for `free`/`delete`.
