# Research: sources/systemtap/runtime/dyninst/io.c

Source group: `group-007655-2b2b3ff72aff`
Grouped report: `Docs/researches/groups/group-007655-2b2b3ff72aff_research.md`

## `sources/systemtap/runtime/dyninst/io.c`
Dyninst logging/error path built around `_stp_vlog`, `_stp_warn`, `_stp_error`, `_stp_softerror`, `_stp_dbug`, `_stp_exit`. It integrates with dyninst transport by sending warnings/errors as out-of-band data and debug through normal transport when possible. Risks include truncated logs, `_stp_error` not actually forcing exit here, and fallback-to-stderr behavior diverging from normal SystemTap transport semantics.
