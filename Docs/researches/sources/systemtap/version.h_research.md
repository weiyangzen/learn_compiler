# Research: sources/systemtap/version.h

Source group: `group-007672-eb10d83da4ac`
Grouped report: `Docs/researches/groups/group-007672-eb10d83da4ac_research.md`

## `sources/systemtap/version.h`
Purpose: defines how the build composes the extended SystemTap version string from git metadata and optional extra-version configuration.

Important symbols/configuration:
- `STAP_EXTENDED_VERSION` is a macro, not a function, and expands differently depending on `GIT_REPO`.
- In git builds: prefer `GIT_PRETTY_REV` unless `STAP_EXTRA_VERSION` is non-empty, in which case concatenate `GIT_MESSAGE ", " STAP_EXTRA_VERSION`.
- In non-git builds: prefer `STAP_EXTRA_VERSION` when present, otherwise `GIT_MESSAGE`.

Dependencies:
- Relies on preprocessor symbols/macros defined elsewhere: `GIT_REPO`, `STAP_EXTRA_VERSION`, `GIT_MESSAGE`, `GIT_PRETTY_REV`.
- This is build-configuration-sensitive rather than source-runtime logic.

Integration role:
- Centralizes version-string policy for binaries/tools that report SystemTap build identity.
- The distinction between git and non-git sources implies packaging/release builds inject different metadata.

Risks:
- Assumes `STAP_EXTRA_VERSION` is indexable as a string-like macro/expression (`[0]`), so build definitions must match that contract.
- Macro concatenation can be fragile if upstream definitions are not string literals or compatible expressions.

Study notes:
- To understand final version output, inspect the configure/build system definitions for the referenced macros; this header only encodes selection policy.
