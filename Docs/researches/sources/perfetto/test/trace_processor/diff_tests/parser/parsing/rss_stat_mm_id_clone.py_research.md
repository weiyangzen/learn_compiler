# Research: sources/perfetto/test/trace_processor/diff_tests/parser/parsing/rss_stat_mm_id_clone.py

Source group: `group-007565-22c47b6d85b7`
Grouped report: `Docs/researches/groups/group-007565-22c47b6d85b7_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/parsing/rss_stat_mm_id_clone.py`
RSS/mm-id fixture for clone scenarios. It models `vfork/posix_spawn`, later exec-like mm divergence, `CLONE_THREAD` shared-mm threads, and kernel-thread cloning, using `synth_common.CLONE_*` flags. Integration role is ensuring mm ownership transfer/share logic follows clone semantics. Risk is high because the meaning of `curr=true` changes across shared vs replaced mm spaces; this is one of the sharper lifecycle tests.
