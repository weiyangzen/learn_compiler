# Research: sources/llvm-project/llvm/tools/llvm-jitlink/llvm-jitlink.h

Source group: `group-007204-6ce0ed8049da`
Grouped report: `Docs/researches/groups/group-007204-6ce0ed8049da_research.md`

## `sources/llvm-project/llvm/tools/llvm-jitlink/llvm-jitlink.h`
Purpose: shared declarations for the `llvm-jitlink` session model and format-specific registration helpers. Important symbols are `Session`, nested `WaitingOnGraphOpRecorder`, `LazyLinkingSupport`, `FileInfo`, search/info lookup methods, and declarations for `registerELFGraphInfo`, `registerMachOGraphInfo`, `registerCOFFGraphInfo`, and `enableStatistics`; dependencies are ORC core/object/lazy-linking APIs, runtime-dyld checker structures, and regex/support utilities. Integration role: defines the data structures that bind together CLI logic, format-specific graph scanners, and ORC session state; study note is that `waitForFilesLinkedFromEntryPointFile` intentionally waits on file-level linkage side effects, not only symbol reachability.
