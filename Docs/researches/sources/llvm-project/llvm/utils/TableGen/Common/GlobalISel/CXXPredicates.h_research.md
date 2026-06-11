# Research: sources/llvm-project/llvm/utils/TableGen/Common/GlobalISel/CXXPredicates.h

Source group: `group-007278-38b98c6bc392`
Grouped report: `Docs/researches/groups/group-007278-38b98c6bc392_research.md`

## `sources/llvm-project/llvm/utils/TableGen/Common/GlobalISel/CXXPredicates.h`
Purpose: declares the storage object for expanded C++ predicate snippets used by GlobalISel matchers and combiner custom actions.

Important symbols/configuration:
- `CXXPredicateCodePool` is a `DenseMap<hash_code, unique_ptr<CXXPredicateCode>>`.
- Static entry points separate match predicates from custom-action code: `getMatchCode`, `getCustomActionCode`, `getAllMatchCode`, `getAllCustomActionsCode`.
- Public immutable fields are `Code`, `ID`, and `BaseEnumName`.
- `needsUnreachable()` is a simple code-shape heuristic: emit an unreachable path unless the snippet starts with `return`.
- `getEnumNameWithPrefix` lets emitters customize the enum symbol prefix while reusing the stable base name.

Dependencies:
- Uses `DenseMap`, LLVM hashing, `StringRef`, and standard memory/string/vector types.

Integration role:
- Header contract for any GlobalISel backend that emits or references pooled user-supplied C++ fragments.

Risks:
- The comment says code is expected to be pre-trimmed by `CXXPattern`; this class does not sanitize or normalize input itself.
- API exposes static mutable global state; tests or multi-phase generators must manage lifetime assumptions externally.

Study notes:
- Pair this with the `.cpp` to understand that uniqueness is hash-based and ordering is ID-based.
