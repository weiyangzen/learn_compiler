# Research: sources/llvm-project/llvm/utils/gn/get.py

Source group: `group-007286-4193c8f13c0f`
Grouped report: `Docs/researches/groups/group-007286-4193c8f13c0f_research.md`

## `sources/llvm-project/llvm/utils/gn/get.py`
Purpose: Downloads a prebuilt `gn` binary for supported host platforms into `llvm/utils/gn/bin/<platform>/`. Important functions are `download_and_unpack`, `set_executable_bit`, and `get_platform`; integration is with Chrome Infra package URLs and the `gn.py` wrapper. Risks: network-only bootstrap, limited platform detection, and no integrity verification beyond trusting the fetched archive.
