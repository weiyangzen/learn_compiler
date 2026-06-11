# Research: sources/llvm-project/llvm/unittests/Option/Opts.td

Source group: `group-007253-853c72b2e067`
Grouped report: `Docs/researches/groups/group-007253-853c72b2e067_research.md`

## `sources/llvm-project/llvm/unittests/Option/Opts.td`
Purpose: TableGen source defining the synthetic option set used by parsing and marshalling tests.
Important symbols/configuration: multiple option kinds (`Flag`, `Joined`, `Separate`, `CommaJoined`, `MultiArg`, remaining-args variants), aliases, groups, flags, visibilities, multiline help text, `KeyPathAndMacro`, `MarshallingInfoFlag`, `ImpliedByAnyOf`.
Dependencies: `llvm/Option/OptParser.td`.
Integration role: sole source of truth for generated `Opts.inc`; directly drives parser tables and marshalling metadata under test.
Risks: many tests assume exact declaration order and option text; edits here have broad golden-test impact.
Study notes: compact showcase of nearly every option-definition feature used by LLVM’s option parser generator.
