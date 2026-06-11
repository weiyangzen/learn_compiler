# Research: sources/mold/third-party/tbb/integration/linux/env/vars.sh

Source group: `group-007405-d979ff34bd2b`
Grouped report: `Docs/researches/groups/group-007405-d979ff34bd2b_research.md`

## `sources/mold/third-party/tbb/integration/linux/env/vars.sh`
- Purpose: sourced shell setup for oneTBB on Linux; resolves `TBBROOT`, chooses `intel64` or `ia32`, validates the expected library layout, and prepends compiler/runtime search paths.
- Important symbols/configuration: `get_script_path`, `_vars_get_proc_name`, `prepend_path`, `TBB_TARGET_ARCH`, `TBB_ARCH_SUFFIX`, `TBB_LIB_NAME=libtbb.so.12`, optional `SETVARS_ARGS` override.
- Dependencies/integration role: depends on shell builtins plus `ps`, `readlink`, `expr`, `grep`; exports `LIBRARY_PATH`, `LD_LIBRARY_PATH`, `CPATH`, `CMAKE_PREFIX_PATH`, and `PKG_CONFIG_PATH` for downstream builds/tooling.
- Risks/study notes: shell-source detection is intentionally elaborate and shell-specific; layout detection hard-codes `gcc4.8` subdirs for one layout; behavior depends on the script being sourced, not executed.
