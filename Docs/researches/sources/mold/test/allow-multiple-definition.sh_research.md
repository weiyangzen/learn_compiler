# Research: sources/mold/test/allow-multiple-definition.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/allow-multiple-definition.sh`
Checks duplicate-definition policy toggles. Default link must fail for two `main` definitions, while `-allow-multiple-definition` and `-z,muldefs` must permit linking. This covers command-line compatibility and duplicate-symbol gating.
