# Research: sources/llvm-project/llvm/utils/gn/secondary/third-party/unittest/BUILD.gn

Source group: `group-007290-0aec4a077889`
Grouped report: `Docs/researches/groups/group-007290-0aec4a077889_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/third-party/unittest/BUILD.gn`
Defines `googletest_config` and static library `gtest` from bundled gmock/gtest sources, adding Windows/thread/RTTI defines and removing LLVM warning/no-rtti configs. Role is the third-party gtest packaging layer for GN. Risk/study: local config overrides are intentional and necessary for gtest compatibility.
