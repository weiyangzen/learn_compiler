# Research: sources/systemtap/runtime/dyninst/arith.c

Source group: `group-007655-2b2b3ff72aff`
Grouped report: `Docs/researches/groups/group-007655-2b2b3ff72aff_research.md`

## `sources/systemtap/runtime/dyninst/arith.c`
Implements dyninst-side arithmetic helpers `_stp_div64`, `_stp_mod64`, `_stp_random_u_init`, `_stp_random_u`, `_stp_random_pm`. Dependencies are libc/time/random-device APIs; it mirrors kernel semantics for divide-by-zero error strings but uses a simple LCG RNG. Risks are weak randomness, non-thread-safe static seed initialization, and signed negation edge cases inherited from the kernel version.
