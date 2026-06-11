# Research: sources/llvm-project/llvm/tools/llvm-objcopy/CMakeLists.txt

Source group: `group-007207-2a34be6bab96`
Grouped report: `Docs/researches/groups/group-007207-2a34be6bab96_research.md`

## `sources/llvm-project/llvm/tools/llvm-objcopy/CMakeLists.txt`
Build wiring for the multi-call `llvm-objcopy` binary and its symlinked personalities. It declares link components (`Object`, `ObjCopy`, `Option`, `Support`, `TargetParser`, `MC`, `BinaryFormat`), generates parser tables from `ObjcopyOpts.td`, `InstallNameToolOpts.td`, `BitcodeStripOpts.td`, `StripOpts.td`, and `ExtractBundleEntryOpts.td`, then builds one tool plus symlinks like `llvm-strip`, `llvm-bitcode-strip`, and `llvm-install-name-tool`. Integration role is important: personality detection in runtime code depends on these installed names. Risk/study note: adding a new personality requires both TableGen generation and a symlink or distinct executable name path here.
