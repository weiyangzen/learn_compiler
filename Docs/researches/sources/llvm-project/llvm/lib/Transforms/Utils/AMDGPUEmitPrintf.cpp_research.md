# Research: sources/llvm-project/llvm/lib/Transforms/Utils/AMDGPUEmitPrintf.cpp

Source group: `group-006686-c9264218e702`
Grouped report: `Docs/researches/groups/group-006686-c9264218e702_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/AMDGPUEmitPrintf.cpp`
- Purpose: lowers `printf` on AMDGPU into device-library calls, with two modes: immediate hostcall-style append APIs and buffered frame construction.
- Important symbols: `emitAMDGPUPrintfCall()` is the entry point; non-buffered path uses `callPrintfBegin`, `callAppendArgs`, `appendArg`, `appendString`; buffered path uses `callBufferedPrintfStart()` to size/allocate a frame, writes a control dword plus either MD5-hashed constant format metadata or raw strings, then serializes arguments with `callBufferedPrintfArgPush()`.
- Configuration/protocol: hardwires runtime entry points `__ockl_printf_begin`, `__ockl_printf_append_args`, `__ockl_printf_append_string_n`, and `__printf_alloc`; emits/extends named metadata `llvm.printf.fmts`; buffered control dword encodes stdout/stderr bit, const-format bit, and frame size.
- Dependencies: relies on `IRBuilder`, `DataLayout`, `getConstantStringInfo`, `DataExtractor`, `MD5`, pointer alignment queries, and AMDGPU runtime ABI conventions.
- Integration role: utility code, not a pass; expected to be called by AMDGPU lowering code that has already parsed a `printf`-like call into IR `Args`.
- Risks: multiple semantic assumptions are hardcoded: only certain scalar/pointer/double types fit the non-string append ABI; string-specifier detection is format-string text scanning and trusts frontend warnings for mismatches; buffered layout must stay synchronized with runtime decoding.
- Study notes: understand the two lowering modes separately. Buffered mode is ABI-oriented serialization logic; non-buffered mode is simpler but less efficient because it may issue one hostcall per appended argument.
