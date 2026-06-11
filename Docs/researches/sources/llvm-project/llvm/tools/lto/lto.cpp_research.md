# Research: sources/llvm-project/llvm/tools/lto/lto.cpp

Source group: `group-007218-1fc07cb92d87`
Grouped report: `Docs/researches/groups/group-007218-1fc07cb92d87_research.md`

## `sources/llvm-project/llvm/tools/lto/lto.cpp`
Purpose: large C API implementation for libLTO and legacy ThinLTO entry points.

Important symbols/configuration:
- Global process state: `sLastErrorString`, `initialized`, `optionParsingState`, `LTOContext`, `RuntimeLibcallSymbols`.
- `lto_initialize()` performs once-only target initialization, sets a diagnostic handler on a static `LLVMContext`, and caches runtime libcall symbols.
- `LibLTOCodeGenerator` wraps `LTOCodeGenerator` and owns compiled object buffers plus optional owned context.
- Exposes module creation APIs from file/fd/memory/local context, codegen creation/configuration, debug option parsing, compile/optimize entry points, and ThinLTO cache/process APIs.

Dependencies/integration:
- Bridges the C header `llvm-c/lto.h` to legacy `LTOModule`, `LTOCodeGenerator`, and `ThinLTOCodeGenerator`.
- Relies heavily on `codegen::RegisterCodeGenFlags` and command-line option globals for configuration.
- Uses LLVM diagnostics to populate the global last-error string.

Risks:
- Multiple comments explicitly note “not thread safe”; global error state, init state, option parsing state, and shared context are process-global.
- `lto_module_get_target_triple` returns `unwrap(mod)->getTargetTriple().str().c_str()`, which appears to return a pointer into a temporary string; same lifetime concern exists anywhere `.str().c_str()` is returned directly.
- Command-line option parsing is stateful and order-sensitive (`lto_set_debug_options` vs `lto_codegen_debug_options*`).
- ThinLTO cache settings are legacy/experimental and include a documented false-hit caveat for differing `mcmodel`s.

Study notes:
- This file is the ABI-critical core of the subset: when reading it, separate lifetime/thread-safety concerns from functional codegen behavior.
