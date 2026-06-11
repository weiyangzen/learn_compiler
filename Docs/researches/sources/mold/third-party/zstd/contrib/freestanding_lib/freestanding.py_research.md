# Research: sources/mold/third-party/zstd/contrib/freestanding_lib/freestanding.py

Source group: `group-007433-1a411edca47d`
Grouped report: `Docs/researches/groups/group-007433-1a411edca47d_research.md`

## `sources/mold/third-party/zstd/contrib/freestanding_lib/freestanding.py`
- **Purpose / symbols:** Generator for a freestanding zstd source tree. Major pieces are `PartialPreprocessor` for hardwiring simple `#if/#ifdef` logic, `Freestanding` for copying/filtering/rewrite passes, and CLI options for defines, undefines, replacements, include rewrites, sed-style substitutions, SPDX insertion, and external xxHash handling.
- **Dependencies / role / risks / notes:** This script is central to the Linux-kernel port flow: it copies selected `lib/` sources, removes threading/unsupported paths, rewrites headers, and normalizes macros. It only handles a constrained subset of preprocessor syntax, so its correctness is heuristic rather than compiler-complete; the companion kernel tests and `macro-test.sh` exist partly to validate its output. Study `_preprocess_once()`, `_handle_if_block()`, and `go()` for the transformation pipeline.
