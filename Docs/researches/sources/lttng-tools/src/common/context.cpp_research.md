# Research: sources/lttng-tools/src/common/context.cpp

Source group: `group-007330-1eec9fcb0da0`
Grouped report: `Docs/researches/groups/group-007330-1eec9fcb0da0_research.md`

## `sources/lttng-tools/src/common/context.cpp`
- Implements parsing of application context strings of the form `"$app.provider:context"`.
- Important symbols:
  - `parse_application_context()` validates prefix, finds `:`, allocates/copies provider and context name substrings, and returns them through out-parameters.
- Dependencies: local header, logging/macros, C string/memory routines.
- Integration role:
  - Small parser utility for context specification handling.
- Risks:
  - Uses manual allocation/copying and has several boundary conditions; callers must free outputs only on success.
  - Provider extraction intentionally includes the leading `.` by copying from `sizeof(app_ctx_prefix) - 1`; worth verifying against expected consumer format.
- Study notes:
  - Read together with the header comment to confirm whether returned provider names are intended to include the dot separator.
