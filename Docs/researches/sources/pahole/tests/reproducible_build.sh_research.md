# Research: sources/pahole/tests/reproducible_build.sh

## Purpose
`reproducible_build.sh` checks that BTF generated from parallel DWARF loading with reproducible-build settings matches BTF generated serially.

## Important APIs/Data Structures
The script uses `vmlinux`, `outdir`, `nr_proc`, per-thread detached BTF files, and `bpftool` dumps. It sets `PAHOLE_LANG_EXCLUDE=rust` to keep Rust CUs out of pahole and pfunct behavior.

## Control Flow
It resolves vmlinux, generates a serial detached BTF file with `pahole --btf_features=default`, dumps it through `bpftool`, then loops from one to the number of online processors. For each thread count it starts `pahole -jN --btf_features=default,reproducible_build`, briefly samples `ps -L -C pahole` to verify worker count, waits for completion, dumps the resulting BTF, and diffs it against the serial dump.

## Dependencies
It depends on Bash, `pahole`, `bpftool`, `getconf`, `ps`, `grep`, `wc`, `diff`, `seq`, and `test_lib.sh`. It requires a vmlinux file with DWARF suitable for BTF generation.

## Integration Points
This test covers `pahole.c` BTF encoding, `--btf_features`, `--reproducible_build`, and `-j/--jobs`, plus loader behavior controlled by `PAHOLE_LANG_EXCLUDE`.

## Risks
Thread-count sampling via `ps` is timing-sensitive and process-name-sensitive; unrelated `pahole` processes could skew counts. The loop can be expensive on systems with many CPUs. Differences in `bpftool` dump formatting can cause false failures even if BTF content is equivalent.

## Test/Build Signals
Pass means each parallel reproducible BTF dump is byte-for-text identical to the serial `bpftool btf dump` output and the expected number of worker threads was observed.
