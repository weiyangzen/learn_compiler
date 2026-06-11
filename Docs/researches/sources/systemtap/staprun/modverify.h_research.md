# Research: sources/systemtap/staprun/modverify.h

Source group: `group-007664-ddebdb9d6299`
Grouped report: `Docs/researches/groups/group-007664-ddebdb9d6299_research.md`

## `sources/systemtap/staprun/modverify.h`
Purpose: small interface for module signature verification.

Important symbols/configuration:
- `verify_module(...)`.
- Return codes:
  - `MODULE_OK`
  - `MODULE_UNTRUSTED`
  - `MODULE_CHECK_ERROR`
  - `MODULE_ALTERED`

Dependencies:
- Requires `off_t` in callers.

Integration role:
- Shared contract between verification implementation and module-loading logic.

Risks:
- No include guards; relies on current include patterns to avoid duplicate inclusion problems.

Study notes:
- The numeric split between “untrusted” (`0`) and hard errors (`<0`) is useful when reading callers.
