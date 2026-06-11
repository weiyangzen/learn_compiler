# Research: sources/perfetto/python/generators/diff_tests/utils.py

Source group: `group-007479-e00ce31cbe88`
Grouped report: `Docs/researches/groups/group-007479-e00ce31cbe88_research.md`

## `sources/perfetto/python/generators/diff_tests/utils.py`
Purpose: shared utilities for descriptor loading, terminal colors, environment setup, Ctrl+C handling, trace descriptor resolution, and text diffs.

Important symbols/configuration: `ProtoManager` loads `FileDescriptorSet`s and builds dynamic message classes via `message_factory.GetMessages`. `ColorFormatter` conditionally emits ANSI colors. `get_env()` injects `PERFETTO_BINARY_PATH` and platform-specific toolchain directories. `setup_ctrl_c_handler()` installs a group-aware SIGINT handler.

Dependencies/integration: used across runner, executors, and trace generation. `get_trace_descriptor_path()` encodes the expected generated-descriptor layout, including `gcc_like_host` fallback.

Risks/study notes: `read_all_tests()` appears to call `discover_and_load_tests(name_filter)` with a missing `enabled_modules` argument relative to the visible loader signature, suggesting skew or dead code in this subset. Ctrl+C handling uses `os._exit`, favoring fast shutdown over cleanup hooks.
