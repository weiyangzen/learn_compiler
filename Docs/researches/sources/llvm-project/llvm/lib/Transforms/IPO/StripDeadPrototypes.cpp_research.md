# Research: sources/llvm-project/llvm/lib/Transforms/IPO/StripDeadPrototypes.cpp

Source group: `group-006652-462656c85d19`
Grouped report: `Docs/researches/groups/group-006652-462656c85d19_research.md`

## `sources/llvm-project/llvm/lib/Transforms/IPO/StripDeadPrototypes.cpp`
Purpose: tiny cleanup IPO pass that removes unused external declarations for functions and global variables.

Important symbols/configuration:
- `stripDeadPrototypes(Module&)` performs the work.
- `NumDeadPrototypes` counts removed function declarations.

Dependencies:
- Only needs `Module` traversal and `make_early_inc_range` to erase while iterating.

Integration role:
- Deletes dead function prototypes (`isDeclaration() && use_empty()`) and dead global declarations with the same condition.
- New-PM wrapper is `StripDeadPrototypesPass::run`, returning `none()` on change.

Risks:
- Intentionally narrow: it only removes declarations with zero uses. Anything referenced indirectly, via metadata-like IR uses, or later materialized elsewhere is preserved because `use_empty()` would be false.

Study notes:
- This file is simple but commonly useful late in pipelines after IPO/internalization removes the last uses of external decls.
