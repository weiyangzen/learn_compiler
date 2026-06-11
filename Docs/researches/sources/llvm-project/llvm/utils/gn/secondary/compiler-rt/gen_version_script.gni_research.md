# Research: sources/llvm-project/llvm/utils/gn/secondary/compiler-rt/gen_version_script.gni

Source group: `group-007287-6f405422c993`
Grouped report: `Docs/researches/groups/group-007287-6f405422c993_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/compiler-rt/gen_version_script.gni`
Defines `gen_version_script`, another wrapper around `gen_dynamic_list.py`, this time producing linker version scripts from multiple runtime libraries and an `extra` file. Like `gen_dynamic_list`, it no-ops on macOS/Windows. Risk is platform-specific export control silently disappearing on unsupported hosts.
