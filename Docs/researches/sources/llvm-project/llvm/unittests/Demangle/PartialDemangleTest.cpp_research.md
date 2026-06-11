# Research: sources/llvm-project/llvm/unittests/Demangle/PartialDemangleTest.cpp

Source group: `group-007241-7c11835fea5d`
Grouped report: `Docs/researches/groups/group-007241-7c11835fea5d_research.md`

## `sources/llvm-project/llvm/unittests/Demangle/PartialDemangleTest.cpp`
- **Purpose:** Exercises `ItaniumPartialDemangler` APIs for decomposing mangled function names into context/base/return/parameter components and metadata flags.
- **Important symbols/configuration:** `NamesToTest` is a large corpus covering lambdas, constructors/destructors, templates, ABI tags, and fixed-point types; tests cover classification (`isFunction`, `isData`, `isSpecialName`, `isCtorOrDtor`), swap behavior, failure handling, and buffer reallocation semantics.
- **Dependencies:** `llvm/Demangle/Demangle.h`, manual heap buffer management, and GoogleTest.
- **Integration role:** Defines the contract for clients that need structured access to Itanium mangled names without full pretty-printing only.
- **Risks:** Exact split outputs are brittle and intentionally comprehensive. Buffer API tests depend on precise ownership/reallocation behavior.
- **Study notes:** Strong reference for the partial demangler’s non-string-returning API surface.
