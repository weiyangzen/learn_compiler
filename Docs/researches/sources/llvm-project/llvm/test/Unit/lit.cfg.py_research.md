# Research: sources/llvm-project/llvm/test/Unit/lit.cfg.py

Source group: `group-006994-029c6c52739a`
Grouped report: `Docs/researches/groups/group-006994-029c6c52739a_research.md`

## `sources/llvm-project/llvm/test/Unit/lit.cfg.py`
Purpose: main lit config for LLVM unit tests. Important symbols/config: uses `lit.formats.GoogleTest(config.llvm_build_mode, "Tests", run_under=config.gtest_run_under)`, sets source/exec root to `${llvm_obj_root}/unittests`, propagates `TMP`, `TEMP`, `HOME`, sanitizer env vars, and on Windows prepends `config.shlibdir` to `PATH` and forwards `SYSTEMDRIVE`. Dependencies/integration: depends on site config values and lit’s GoogleTest runner; this is the bridge between built unit-test binaries and the common test harness. Risks/study notes: visible code uses `sys.platform` but does not import `sys` here, implying it relies on site config import state or is a latent bug in isolation.
