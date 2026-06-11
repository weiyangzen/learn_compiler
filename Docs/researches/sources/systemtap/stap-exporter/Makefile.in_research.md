# Research: sources/systemtap/stap-exporter/Makefile.in

Source group: `group-007661-99c1a5e87bd4`
Grouped report: `Docs/researches/groups/group-007661-99c1a5e87bd4_research.md`

## `sources/systemtap/stap-exporter/Makefile.in`
- Purpose: generated Automake output corresponding to `Makefile.am`, carrying configure substitutions and conditional install logic for `stap-exporter`.
- Important symbols/config: preserves `@HAVE_PYTHON3_PROBES_TRUE@` conditionals for `man8_MANS`, `sbin_SCRIPTS`, generated script rule, local install/uninstall hooks, and cleanup.
- Dependencies: configure-time substitutions for toolchain, install dirs, feature flags, Python variables, and standard Automake helper macros.
- Integration role: actual build-system artifact consumed by `make`; operationally mirrors `Makefile.am` but with expanded Automake machinery.
- Risks/study notes: generated file should generally not be hand-edited; useful mainly to confirm how conditionals are materialized and what install targets exist in built tarballs.
