# Research: sources/perfetto/gn/standalone/toolchain/msvc.gni

Source group: `group-007461-f2770256ffd7`
Grouped report: `Docs/researches/groups/group-007461-f2770256ffd7_research.md`

## `sources/perfetto/gn/standalone/toolchain/msvc.gni`
- Windows host helper that runs `win_find_msvc.py` and derives SDK/lib/include/bin paths such as `win_sdk_lib_dir`, `win_msvc_bin_dir`, and `win_msvc_sys_lib_flags`.
- Integration supports both MSVC and `clang-cl` builds by exporting library/include path state. Risks: discovery assumes specific Visual Studio/SDK installation layouts and comments note weak error reporting/manual override expectations.
