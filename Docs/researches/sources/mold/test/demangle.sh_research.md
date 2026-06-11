# Research: sources/mold/test/demangle.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/demangle.sh`
Purpose: exercises `-demangle`, `-no-demangle`, and default behavior for C++ vs plain C unresolved symbols. Important symbols/config: unresolved `_Z3fooii` and `Pi`; default and `-demangle` should show `foo(int, int)`, `-no-demangle` should show raw mangling, plain C symbol stays `Pi`. Dependencies/integration: diagnostic formatting regression. Risks/study notes: ensures demangling is opt-out by default for C++-style names only.
