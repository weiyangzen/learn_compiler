# Research: sources/mold/third-party/zstd/contrib/linux-kernel/test/Makefile

Source group: `group-007433-1a411edca47d`
Grouped report: `Docs/researches/groups/group-007433-1a411edca47d_research.md`

## `sources/mold/third-party/zstd/contrib/linux-kernel/test/Makefile`
- **Purpose / configuration:** User-space test harness for the generated kernel port. Builds a static archive `liblinuxzstd.a` from the generated `../linux/lib/zstd` sources, plus `test` and `static_test`; `run-test` executes `macro-test.sh`, `test`, and `static_test`.
- **Integration / risks / notes:** This is the main regression net for `freestanding.py` output. It injects test-only include shims and disables ASan workspace poisoning. Risk is partial coverage: it validates buildability and a few smoke tests, not full kernel integration.
