# Research: sources/mold/test/protected.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/protected.sh`
Purpose: runtime test of `protected` visibility semantics. Important symbols/config: DSO defines protected `foo`, `bar` calling `foo`, and `baz` returning itself; executable defines interposing `foo` and `baz`. Runtime expects `foo()` from exe, `bar()` still using DSO’s protected `foo`, and `baz == baz()` false. Dependencies/integration: strong demonstration of protected binding rules. Risks/study notes: excellent study file for protected vs default interposition.
