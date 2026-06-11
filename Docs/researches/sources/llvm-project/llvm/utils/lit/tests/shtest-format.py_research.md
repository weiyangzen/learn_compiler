# Research: sources/llvm-project/llvm/utils/lit/tests/shtest-format.py

Source group: `group-007292-ceb300649d5e`
Grouped report: `Docs/researches/groups/group-007292-ceb300649d5e_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/shtest-format.py`
Main integration test for `ShTest`. It covers internal and external shell failures, output/stderr capture, bad encoding/control chars, missing `RUN:` lines, REQUIRES/UNSUPPORTED/XFAIL expression handling, directory-local unsupported config, XPASS behavior, and XUnit XML serialization. This is the central behavioral contract for lit’s shell-based test format. Risk/study note: many assertions rely on exact human-readable formatting and XML escaping.
