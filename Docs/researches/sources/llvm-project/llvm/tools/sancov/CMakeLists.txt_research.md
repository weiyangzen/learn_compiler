# Research: sources/llvm-project/llvm/tools/sancov/CMakeLists.txt

Source group: `group-007219-916299e319fb`
Grouped report: `Docs/researches/groups/group-007219-916299e319fb_research.md`

## `sources/llvm-project/llvm/tools/sancov/CMakeLists.txt`
Purpose: build definition for the `sancov` tool, including TableGen-generated option parser support.  
Important symbols/config: `LLVM_LINK_COMPONENTS`, `LLVM_TARGET_DEFINITIONS Opts.td`, `tablegen(... -gen-opt-parser-defs)`, `add_public_tablegen_target(SancovOptsTableGen)`, `add_llvm_tool(sancov ... GENERATE_DRIVER)`.  
Integration/risk/study notes: `Opts.td` is part of the build contract; changing CLI grammar there requires regenerated parser defs.
