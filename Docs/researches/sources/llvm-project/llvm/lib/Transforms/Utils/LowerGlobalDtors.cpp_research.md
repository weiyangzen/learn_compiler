# Research: sources/llvm-project/llvm/lib/Transforms/Utils/LowerGlobalDtors.cpp

Source group: `group-006693-d69862c51cf6`
Grouped report: `Docs/researches/groups/group-006693-d69862c51cf6_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/LowerGlobalDtors.cpp`
Purpose: replaces `@llvm.global_dtors` with constructor-registered wrappers that call `__cxa_atexit`, moving destructor semantics into standard runtime registration.

Important symbols/configuration:
- `runImpl` validates the `llvm.global_dtors` array shape `(int, ptr, ptr)`, groups entries by priority and associated object, synthesizes `call_dtors...` and `register_call_dtors...` helpers, and appends the registration helpers to `@llvm.global_ctors`.
- Declares/uses `__cxa_atexit` and `__dso_handle`.
- Special-case: if `__cxa_atexit` is exactly defined and its first arg is unused, the pass treats it like a stub and just erases `llvm.global_dtors`.
- Provides both legacy and new PM pass wrappers, preserving CFG analyses when changed.

Dependencies:
- Module-level IR construction plus `appendToGlobalCtors`.

Integration role:
- Normalizes global destructor handling into explicit IR/runtime calls, useful for targets/toolchains expecting ctor-based registration.

Risks:
- Input validation is intentionally narrow; malformed or non-canonical `llvm.global_dtors` is ignored rather than rewritten.
- Grouping behavior preserves order within priority and associated-object runs only as represented in the initializer.
- Failure path on `__cxa_atexit` registration traps immediately, which is correct but intentionally harsh.

Study notes:
- The grouping map structure captures the exact lowering policy: priority first, then contiguous associated-object batches.
- Good file for understanding LLVM’s module-level lowering style and legacy/new PM coexistence.
