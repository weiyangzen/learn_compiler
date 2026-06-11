# Research: sources/mold/test/cmdline.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/cmdline.sh`
Simple negative tests for unknown option spelling. Inputs like `-zfoo`, `-z foo`, and bogus long/short options must all report `unknown command line option`. This guards parser diagnostics.
