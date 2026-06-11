# Research: sources/mold/third-party/zstd/tests/fuzz/fuzz.py

Source group: `group-007450-0e6ae7bd1d53`
Grouped report: `Docs/researches/groups/group-007450-0e6ae7bd1d53_research.md`

## `sources/mold/third-party/zstd/tests/fuzz/fuzz.py`
- Purpose: Python CLI for fuzz build/run workflows: build, libFuzzer, AFL, regression, corpus generation, minimization, zipping, and target listing.
- Key symbols/config: `TARGET_INFO`, environment-derived tool paths, parser helpers, sanitizer-flag inference, `build()`, `libfuzzer()`, `afl()`, `regression()`, `gen()`, `minimize()`, `zip_cmd()`.
- Dependencies/integration: shells out to `make`, fuzz binaries, `decodecorpus`, `zstd`, `zip`, `wget/curl`; maps each fuzz target to expected input kind and frame kind for corpus generation.
- Risks/study notes: `gen()`’s docstring says it prepends RNG seed bytes, but the implementation only copies sample bytes; the computed `number` override for dictionary targets is unused when invoking `decodecorpus`. Build mode always runs `make clean` first, so it is intentionally destructive to the local fuzz build directory.
