# Research: sources/lttng-tools/src/common/context.hpp

Source group: `group-007330-1eec9fcb0da0`
Grouped report: `Docs/researches/groups/group-007330-1eec9fcb0da0_research.md`

## `sources/lttng-tools/src/common/context.hpp`
- Declares the application-context parser utility.
- Important symbols:
  - `parse_application_context(const char *str, char **provider_name, char **ctx_name)`.
- Dependencies: only common macros.
- Integration role:
  - Public declaration for parsing `$app.*` context strings in command/config handling code.
- Risks:
  - Ownership contract is manual and must be followed by callers.
- Study notes:
  - Header comment is the main contract; implementation details are in `context.cpp`.
