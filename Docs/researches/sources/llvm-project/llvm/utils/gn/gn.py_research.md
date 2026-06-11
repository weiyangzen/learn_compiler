# Research: sources/llvm-project/llvm/utils/gn/gn.py

Source group: `group-007286-4193c8f13c0f`
Grouped report: `Docs/researches/groups/group-007286-4193c8f13c0f_research.md`

## `sources/llvm-project/llvm/utils/gn/gn.py`
Purpose: Wrapper that finds a usable `gn` binary and injects the LLVM-specific `--dotfile=` and `--root=` arguments automatically. Important pieces are `THIS_DIR`, `ROOT_DIR`, `get_platform`, `print_no_gn`, and the special-case that avoids extra args for `gn help`; integration is with either system `gn` or binaries downloaded by `get.py`. Risks: uses `shell=True` just to probe `gn --version`, and path resolution depends on current working directory relative calculations.
