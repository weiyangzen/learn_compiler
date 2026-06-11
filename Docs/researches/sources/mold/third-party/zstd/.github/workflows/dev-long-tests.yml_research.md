# Research: sources/mold/third-party/zstd/.github/workflows/dev-long-tests.yml

Source group: `group-007433-1a411edca47d`
Grouped report: `Docs/researches/groups/group-007433-1a411edca47d_research.md`

## `sources/mold/third-party/zstd/.github/workflows/dev-long-tests.yml`
- **Purpose / configuration:** Long-running CI suite for PRs to `dev`, `release`, and `actionsTest`, with concurrency cancellation. Covers `make test`, macOS, 32-bit runs, sanitizer builds (`asan`, `ubsan`, `msan`, `tsan`), fuzzing, OSS-Fuzz CIFuzz, QEMU ARM, Windows MinGW long tests, and valgrind.
- **Integration / risks / notes:** This is the deep correctness/stability net around zstd’s core code and build permutations. It depends heavily on top-level make targets, special env vars like `FUZZER_FLAGS`, `ZSTREAM_TESTTIME`, and selective external-library disabling for MSan. Risk is high CI complexity and long feedback loops; comments document known unsupported combinations such as UBSan+32-bit clang under GitHub CI.
