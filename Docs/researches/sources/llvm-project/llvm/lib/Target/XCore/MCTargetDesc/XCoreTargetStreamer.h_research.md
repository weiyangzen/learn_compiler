# Research: sources/llvm-project/llvm/lib/Target/XCore/MCTargetDesc/XCoreTargetStreamer.h

Source group: `group-006636-19a902a14fa4`
Grouped report: `Docs/researches/groups/group-006636-19a902a14fa4_research.md`

## `sources/llvm-project/llvm/lib/Target/XCore/MCTargetDesc/XCoreTargetStreamer.h`
Declares `XCoreTargetStreamer`, an `MCTargetStreamer` subclass with virtual hooks for `.cc_top`/`.cc_bottom` emission on data and function boundaries.

The default methods are empty; `XCoreMCTargetDesc.cpp` provides the asm-streamer override that writes textual directives. Integration role: target-specific streamer interface shared between asm printer and MC target registration.

Risk/study note: there is no object-streamer specialization shown here, so these directives appear to matter mainly for textual assembly emission.
