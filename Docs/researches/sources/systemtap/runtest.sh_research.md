# Research: sources/systemtap/runtest.sh

Source group: `group-007655-2b2b3ff72aff`
Grouped report: `Docs/researches/groups/group-007655-2b2b3ff72aff_research.md`

## `sources/systemtap/runtest.sh`
Test harness wrapper that sets runtime/tapset env vars, optionally augments `LD_LIBRARY_PATH` for local elfutils, captures stdout/stderr/rc into `testresults`, and deletes logs on expected pass/fail conventions based on path matching `ok/`. It integrates repository tests with lightweight result retention. Risks are convention-heavy success logic, minimal quoting around some path derivations, and implicit dependence on test layout.
