# Research: sources/mold/test/bsymbolic-functions.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/bsymbolic-functions.sh`
Checks `-Bsymbolic-functions`. Function references inside the DSO should bind locally (`bar == bar()` false from the executable’s perspective), while data references like `foo` remain interposable. This matches `is_protected`’s function-only mode.
