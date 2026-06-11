# Research: sources/mold/test/arch-x86_64-lto-comdat-mixed.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/arch-x86_64-lto-comdat-mixed.sh`
Regression for mixed LTO and regular-object COMDAT ownership. It reproduces the exact case described in `passes.cc`: an LTO COMDAT must not steal ownership from a reachable regular object if that would discard needed members. Passing means the LTO COMDAT fallback logic is correct.
