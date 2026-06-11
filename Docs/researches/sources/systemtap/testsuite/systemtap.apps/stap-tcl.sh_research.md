# Research: sources/systemtap/testsuite/systemtap.apps/stap-tcl.sh

Source group: `group-007667-467508a2a240`
Grouped report: `Docs/researches/groups/group-007667-467508a2a240_research.md`

## `sources/systemtap/testsuite/systemtap.apps/stap-tcl.sh`
- Build helper that downloads and builds a Tcl release with `--enable-dtrace` into a local install prefix.
- Important configuration: `tclrelease=8.6b1`, patches `tests/all.tcl` to force single-process mode, renames `obj.test`, and injects `SYSTEMTAP_INCLUDES` into `CPPFLAGS`.
- Integration role: prepares an external app whose SDT/DTrace markers are needed by tests.
- Risks/study notes: uses HTTP SourceForge download flow and assumes `wget`, `tar`, `make`, network access, and specific Tcl source layout.
