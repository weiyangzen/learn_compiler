# Research: sources/systemtap/runtime/dyninst/stapdyn.h

Source group: `group-007655-2b2b3ff72aff`
Grouped report: `Docs/researches/groups/group-007655-2b2b3ff72aff_research.md`

## `sources/systemtap/runtime/dyninst/stapdyn.h`
Public dyninst ABI header exposing session lifecycle, probe metadata accessors, entry functions, shared-memory setup, global setter, and exit status APIs; also defines `STAPDYN_PROBE_FLAG_*` and an aarch64 `pt_regs` compatibility struct. It is binary-tooling relevant because stapdyn/mutators depend on these stable signatures. Risks are ABI drift sensitivity and cross-arch struct compatibility.
