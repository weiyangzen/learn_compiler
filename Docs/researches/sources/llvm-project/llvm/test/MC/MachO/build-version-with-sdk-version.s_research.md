# Research: sources/llvm-project/llvm/test/MC/MachO/build-version-with-sdk-version.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/build-version-with-sdk-version.s`
Purpose: positive object-encoding test for `.build_version ... sdk_version ...` on macOS. It checks `LC_BUILD_VERSION` fields `Platform: macos`, `Version: 10.13.2`, and `SDK: 10.14.1`. Risk: SDK packing bugs would show up here before linker/runtime consumption.
