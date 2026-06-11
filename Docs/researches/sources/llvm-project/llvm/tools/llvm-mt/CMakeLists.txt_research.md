# Research: sources/llvm-project/llvm/tools/llvm-mt/CMakeLists.txt

Source group: `group-007206-f384fe9a3611`
Grouped report: `Docs/researches/groups/group-007206-f384fe9a3611_research.md`

## `sources/llvm-project/llvm/tools/llvm-mt/CMakeLists.txt`
- Purpose: conditionally builds the Windows manifest merge tool.
- Important symbols/config: hard-gated on `LLVM_ENABLE_LIBXML2`; links `Option`, `Support`, and `WindowsManifest`; generates `Opts.inc` from `Opts.td` via `MtTableGen`.
- Dependencies: libxml2-backed manifest support plus option-table generation.
- Integration role: skips the tool entirely when libxml2 is unavailable.
- Risks: absence of libxml2 silently removes the tool from the build except for a status message.
- Study notes: this file shows the external-library dependency boundary for manifest tooling.
