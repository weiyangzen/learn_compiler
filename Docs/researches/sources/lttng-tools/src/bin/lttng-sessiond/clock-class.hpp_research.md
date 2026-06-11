# Research: sources/lttng-tools/src/bin/lttng-sessiond/clock-class.hpp

Source group: `group-007316-930a3a60eae5`
Grouped report: `Docs/researches/groups/group-007316-930a3a60eae5_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/clock-class.hpp`
- Purpose: declares the immutable base representation of a trace clock class.
- Important symbols: aliases `cycles_t`/`scycles_t`, owning alias `cuptr`, immutable fields `name`, `description`, optional `uuid`, `offset`, `frequency`, protected constructor, virtual `accept()`.
- Dependencies: optional UUID/time compatibility headers, URCU arch/system headers, STL strings/memory.
- Integration role: forms part of the object model for trace classes and supports visitor-based processing.
- Risks and study notes: copy/move are disabled, so instances are intended to be heap-owned and stable once constructed. The visitor interface is the extension point to inspect or emit clock metadata without exposing mutable state.
