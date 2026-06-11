# Research: sources/perfetto/tools/setup_all_configs.py

Source group: `group-007571-e8e01983b5e9`
Grouped report: `Docs/researches/groups/group-007571-e8e01983b5e9_research.md`

## `sources/perfetto/tools/setup_all_configs.py`
- Purpose: mass-generates GN output directories for many host/cross build configurations and optionally builds one target in each.
- Important symbols/config: build matrices in `MAC_BUILD_CONFIGS`, `ANDROID_BUILD_CONFIGS`, `LINUX_BUILD_CONFIGS`, `ANDROID_ARCHS`, `LINUX_ARCHS`; `--ccache`, `--host-only`, `--android`, `--export-compile-commands`, `--build`.
- Dependencies/integration: invokes repo `tools/gn` and `tools/ninja`; uses `compat.quote` for logging; populates `out/<config>`.
- Risks/study notes: skips clang-based cross Linux configs when generating extra arch variants; assumes only Linux and Darwin hosts; can create many out dirs and long-running builds quickly.
