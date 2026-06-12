# Research: sources/ninja/misc/jobserver_test.py

## Purpose

`jobserver_test.py` is an integration-style unittest suite for Ninja's GNU make jobserver client behavior. It creates temporary build directories with synthetic `build.ninja` files, runs the local `./ninja` binary directly or through `misc/jobserver_pool.py`, and verifies that observed command overlap matches the expected token count.

## Important APIs/Data Structures

- `BuildDir` owns a temporary directory, writes `build.ninja`, and provides `ninja_run`, `ninja_spawn`, `ninja_popen`, and `ninja_clean` helpers.
- `generate_build_plan()` and `generate_double_build_plan()` emit small Ninja manifests whose rules invoke `jobserver_test_helper.py`.
- `get_spans()`, `get_spans_for_multiple_builds()`, and `compute_max_overlapped_spans()` parse helper output files containing start/end nanosecond timestamps.
- `JobserverTest` contains the actual `unittest.TestCase` methods, with platform skips for POSIX-only FIFO/pipe tests.
- `default_env` removes inherited `NINJA_STATUS` and `MAKEFLAGS`, sets `TERM=dumb`, and gives tests a controlled environment.

## Control Flow

Each test builds a manifest, runs Ninja with a selected jobserver setup, then reads each generated output file to determine how many commands ran concurrently. `_run_client_test()` covers the main FIFO client flow: full parallelism with all tokens, constrained parallelism with two or one token, explicit `-j1` override behavior, and Linux `taskset` behavior. The pipe test verifies that unsupported pipe-based jobserver auth warns and falls back unless explicit `-j` disables jobserver use. The token-efficiency test manually creates a FIFO, seeds it with tokens, runs two independent Ninja clients, and checks that implicit slots allow the expected staggered concurrency. `test_client_passes_MAKEFLAGS` verifies that spawned commands receive jobserver auth in `MAKEFLAGS`.

## Dependencies

The file depends on Python `unittest`, `tempfile`, `subprocess`, `platform`, `os`, `shlex`, and `ExitStack`. It assumes a built Ninja binary at `./ninja`, the companion `jobserver_pool.py` script, and `jobserver_test_helper.py`. Some paths require POSIX FIFO support and Linux `taskset`.

## Integration Points

The suite exercises Ninja's `BuildConfig`/jobserver integration through the external CLI, not through mocks. The helper output files are the contract between the test harness and the build commands. It also validates how Ninja propagates `MAKEFLAGS` to child commands, which is part of interoperability with recursive make-compatible build tools.

## Risks

The tests are timing-sensitive because they infer scheduling from wall-clock spans. Slow or overloaded machines can increase overlap ambiguity, especially around short sleeps. The FIFO test manipulates file descriptors directly and is POSIX-specific. `NINJA_PATH` assumes tests are run from a directory containing the built binary. Environment leakage is partly controlled but still possible through nonstandard shells or platform utilities.

## Test/Build Signals

Run with `python3 sources/ninja/misc/jobserver_test.py` after building `./ninja`. Passing signals include exact overlap counts for `-j`, FIFO jobserver token counts, expected pipe warning text, successful concurrent client completion, and `MAKEFLAGS` containing `--jobserver-auth=`.
