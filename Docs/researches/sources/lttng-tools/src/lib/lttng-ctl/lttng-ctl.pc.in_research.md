# Research: sources/lttng-tools/src/lib/lttng-ctl/lttng-ctl.pc.in

Source group: `group-007339-b91b83964f3e`
Grouped report: `Docs/researches/groups/group-007339-b91b83964f3e_research.md`

## `sources/lttng-tools/src/lib/lttng-ctl/lttng-ctl.pc.in`
- Purpose: pkg-config template for consumers of liblttng-ctl.
- Key symbols/config: exports `Libs: -L${libdir} -llttng-ctl` and `Cflags: -I${includedir}`; `Requires` fields are empty.
- Dependencies/integration: build/install metadata, not runtime logic.
- Risks/study notes: empty `Requires.private` means transitive link dependencies must be handled by the library itself or by installed `.la`/linker metadata.
