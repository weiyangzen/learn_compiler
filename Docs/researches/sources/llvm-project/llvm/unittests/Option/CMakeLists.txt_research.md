# Research: sources/llvm-project/llvm/unittests/Option/CMakeLists.txt

Source group: `group-007253-853c72b2e067`
Grouped report: `Docs/researches/groups/group-007253-853c72b2e067_research.md`

## `sources/llvm-project/llvm/unittests/Option/CMakeLists.txt`
Purpose: builds `OptionTests` and generates option parser tables from TableGen descriptions.
Important configuration: links `Option` and `Support`; runs `tablegen` twice on `Opts.td` and `SubCommandOpts.td` to produce `Opts.inc` / `SubCommandOpts.inc`; declares `OptsTestTableGen`.
Dependencies: LLVM TableGen pipeline and `add_llvm_unittest`.
Integration role: build glue connecting `.td` specifications to parsing/marshalling/subcommand tests.
Risks: generated include order matters; failures here usually manifest as missing tables or stale generated code.
Study notes: this is the anchor for how the option tests consume generated parser metadata.
