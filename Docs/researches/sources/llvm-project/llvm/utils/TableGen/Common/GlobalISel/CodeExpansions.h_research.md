# Research: sources/llvm-project/llvm/utils/TableGen/Common/GlobalISel/CodeExpansions.h

Source group: `group-007278-38b98c6bc392`
Grouped report: `Docs/researches/groups/group-007278-38b98c6bc392_research.md`

## `sources/llvm-project/llvm/utils/TableGen/Common/GlobalISel/CodeExpansions.h`
Purpose: defines the variable table consumed by `CodeExpander`.

Important symbols/configuration:
- Backed by `StringMap<std::string> Expansions`.
- `declare` is insert-only and intentionally ignores duplicates.
- `redeclare` overwrites existing values.
- `lookup`, `find`, `begin`, and `end` provide read access.

Dependencies:
- Uses `StringMap` and `StringRef`.

Integration role:
- Shared expansion dictionary for placeholder substitution during GlobalISel code emission.

Risks:
- `declare` silently preserves the first value; callers must know whether deduplication or overwrite is intended.
- No validation of variable names or expansion contents.

Study notes:
- The distinction between `declare` and `redeclare` is the only subtlety here.
