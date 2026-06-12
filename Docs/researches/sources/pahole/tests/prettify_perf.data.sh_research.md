# Research: sources/pahole/tests/prettify_perf.data.sh

## Purpose
`prettify_perf.data.sh` validates pahole’s raw-data prettifier by recording a tiny `perf.data` file and using DWARF type information from the `perf` binary to decode selected metadata records.

## Important APIs/Data Structures
The script defines `perf_lacks_type_info()`, `number_of_filtered_perf_record_metadata()`, and `check_expected_number_of_filtered_perf_record_metadata()`. It uses `perf_file_header`, `perf_event_header`, `perf_event_type`, and `perf_user_event_type` as required debug types/enums.

## Control Flow
The test locates `perf`, verifies required DWARF types exist via `pahole -C`, records a short `perf.data`, then runs `pahole -F dwarf -V` with `--header=perf_file_header`, header-derived seek/size expressions, a complex `-C perf_event_header(...)` prototype, and `--prettify`. It counts decoded records for several `PERF_RECORD_*` metadata kinds and compares against expected counts.

## Dependencies
It depends on POSIX shell, `perf`, `pahole`, `grep`, `wc`, and `test_lib.sh`. It also depends on the installed `perf` binary having accessible DWARF type information, possibly via debuginfod as noted in the comments.

## Integration Points
This is a direct integration test for the pretty-printer code in `pahole.c`, especially `struct prototype` parsing, `--header_type`/`--seek_bytes`/`--size_bytes`, enum-to-type mapping, filters, and structured value formatting.

## Risks
The script uses `--header=perf_file_header`, while the argp option in the listed `pahole.c` is named `--header_type`; this may rely on an alias not visible in the listed source or may be stale. Expected record counts can vary with perf/kernel versions. The test skips if debug info is missing, reducing coverage on minimal systems.

## Test/Build Signals
Pass means the prettifier can locate header ranges, decode perf event records, map type enum values, filter by record type, and produce the expected metadata record counts.
