# Research: sources/mold/third-party/xxhash/cli/xsum_sanity_check.c

Source group: `group-007424-943edd4cd285`
Grouped report: `Docs/researches/groups/group-007424-943edd4cd285_research.md`

## `sources/mold/third-party/xxhash/cli/xsum_sanity_check.c`
Purpose: built-in self-test module for `xxhsum`, validating deterministic outputs for XXH32/64/3/128, streaming APIs, custom-secret paths, and secret generation before benchmarks/version output. Important symbols: `XSUM_fillTestBuffer()` creates fixed pseudorandom test input from `PRIME32/PRIME64`; `XSUM_sanityCheck()` drives all vector suites; `XSUM_testXXH*()` cover one-shot, whole-buffer streaming, bytewise streaming, and randomized chunk updates; `XSUM_checkResult{32,64,128}()` abort on mismatch. Dependencies: `xsum_output.h` logging, `xxhash.h` public + static-only APIs (`XXH3_generateSecret*`, state structs, canonical hash types). Integration role: guards portability/regression for the CLI and benchmark entrypoints; if `XSUM_NO_TESTS` is set it degrades to a warning-only stub. Risks/study notes: hardcoded vectors are a compatibility contract, so algorithm changes require vector updates or `XSUM_NO_TESTS=1`; tests intentionally exercise unaligned secrets and boundary sizes to catch off-by-one/secret handling bugs.
