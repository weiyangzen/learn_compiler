# Research: sources/mold/test/canonical-plt.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/canonical-plt.sh`
Tests canonical PLT/function-address equality across a DSO and an object file. `foo == foo()`, `bar == bar()`, and `bar == baz()` must all hold, covering canonical PLT emission and exported callable addresses.
