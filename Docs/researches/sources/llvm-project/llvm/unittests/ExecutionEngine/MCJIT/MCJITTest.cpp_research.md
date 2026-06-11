# Research: sources/llvm-project/llvm/unittests/ExecutionEngine/MCJIT/MCJITTest.cpp

Source group: `group-007241-7c11835fea5d`
Grouped report: `Docs/researches/groups/group-007241-7c11835fea5d_research.md`

## `sources/llvm-project/llvm/unittests/ExecutionEngine/MCJIT/MCJITTest.cpp`
- **Purpose:** Core MCJIT C++ API smoke/regression tests for globals, functions, repeated lookup, and lazy function creation.
- **Important symbols/configuration:** Uses `MCJITTestBase`; covers JITing a global, add function, main-returning function, function returning a global, deep nested call chains (`multiple_functions`), repeated `getPointerToFunction` on an external declaration, and lazy function creator handlers using both raw function pointer and capturing lambda forms.
- **Dependencies:** `DynamicLibrary` for fallback symbol resolution in lazy creator tests, shared MCJIT test base, GoogleTest.
- **Integration role:** Defines expected everyday MCJIT API behavior and records a known bug around `getPointerToGlobal()` in commented-out test form.
- **Risks:** Contains platform exclusions and an ARM-specific exclusion for multiple relocations. Some tests depend on side effects in lazy resolution and host-process symbols.
- **Study notes:** The commented `increment_global` block is useful because it documents a known MCJIT semantic limitation.
