# Research: sources/mold/test/arch-x86_64-section-name.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/arch-x86_64-section-name.sh`
Validates section-name coalescing and `-z keep-text-section-prefix`. With the option, `.text.hot.*`, `.text.startup.*`, etc. should keep distinct output sections; without it they should fold back into generic stems. This directly exercises `get_output_name`.
