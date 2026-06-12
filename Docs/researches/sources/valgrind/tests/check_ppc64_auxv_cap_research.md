# Research: sources/valgrind/tests/check_ppc64_auxv_cap

## Purpose
This shell helper tests whether a named POWER/PPC64 capability appears in the current process auxiliary vector output.

## Important APIs/Data Structures
The main input is `CAPABILITY_WORD`. The script maintains known capability word lists `P_HWCAP_*` and `P_HWCAP2_*` for sanity warnings.

## Control Flow
It warns if the requested word is not in the known list, then runs `LD_SHOW_AUXV=1 /bin/true`, greps `AT_HWCAP` lines for the word, and exits 0 when found or 1 otherwise.

## Dependencies
Depends on glibc-style `LD_SHOW_AUXV`, `/bin/true`, `grep`, and PPC capability names as emitted by the runtime loader.

## Integration Points
Used by regression tests that need to conditionally require POWER features such as VSX or newer architecture levels.

## Risks
Capability naming is libc/runtime dependent and the known list can go stale. The pipeline only searches lines beginning with `AT_HWCAP`, so format changes or separate `AT_HWCAP2` labeling may affect results.

## Test/Build Signals
Runtime exit code is the signal: 0 for present, 1 for absent/errors. Warning text indicates an unrecognized input capability name.
