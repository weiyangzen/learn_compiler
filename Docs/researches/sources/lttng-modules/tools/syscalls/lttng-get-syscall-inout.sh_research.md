# Research: sources/lttng-modules/tools/syscalls/lttng-get-syscall-inout.sh

Source group: `group-007309-ade8bfdb22c1`
Grouped report: `Docs/researches/groups/group-007309-ade8bfdb22c1_research.md`

## `sources/lttng-modules/tools/syscalls/lttng-get-syscall-inout.sh`
Shell helper used during syscall header generation to classify each syscall argument as input, output, or in/out.

Important symbols/configuration:
Reads generic and arch-specific description tables, validates syscall name/arity, extracts the selected argument’s `r/w/rw` marker, and prints `sc_in`, `sc_out`, or `sc_inout`.
`write_inout_description()` prefers `table-syscall-inout-${arch}-override.txt` and falls back to the generic table.

Dependencies and integration:
Consumed by `lttng-syscalls-generate-headers.sh` to choose the right `ctf_*` direction macro in generated syscall exit events.

Risks/study notes:
The parser is regex-heavy and only handles up to 6 syscall arguments with repetitive per-index code. Unknown syscalls default to `sc_inout` with a warning, which is safe but imprecise.
