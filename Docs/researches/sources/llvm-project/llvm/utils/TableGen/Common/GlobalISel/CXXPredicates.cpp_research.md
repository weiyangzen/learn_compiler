# Research: sources/llvm-project/llvm/utils/TableGen/Common/GlobalISel/CXXPredicates.cpp

Source group: `group-007278-38b98c6bc392`
Grouped report: `Docs/researches/groups/group-007278-38b98c6bc392_research.md`

## `sources/llvm-project/llvm/utils/TableGen/Common/GlobalISel/CXXPredicates.cpp`
Purpose: implements pooling and stable ID assignment for expanded C++ predicate/custom-action snippets used by GlobalISel MIR pattern generation.

Important symbols/configuration:
- `CXXPredicateCode::getSorted` returns pool entries ordered by `ID`, not by hash or source text.
- `CXXPredicateCode::get` interns by `hash_value(Code)` and assigns `ID = Pool.size()` on first insert.
- Constructor derives `BaseEnumName` as `"GICombiner" + std::to_string(ID)`.
- Two static pools exist: `AllCXXMatchCode` and `AllCXXCustomActionCode`.

Dependencies:
- Uses LLVM hashing and STL algorithms; depends on declarations in `CXXPredicates.h`.

Integration role:
- Supports later emission stages that need deduplicated C++ predicate bodies and stable enum-like identifiers.

Risks:
- Pool key is only `hash_code`, not the full string; collisions would merge distinct code bodies incorrectly.
- Static global pools imply process-wide state and ordering sensitivity across a generator run.

Study notes:
- The file is intentionally tiny; the main design choice to notice is hash-based interning without collision verification.
