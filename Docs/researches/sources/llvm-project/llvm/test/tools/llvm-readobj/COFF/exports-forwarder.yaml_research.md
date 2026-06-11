# Research: sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/exports-forwarder.yaml

Source group: `group-007187-359102f36f2d`
Grouped report: `Docs/researches/groups/group-007187-359102f36f2d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/exports-forwarder.yaml`
COFF YAML DLL fixture for forwarded exports. The export table encodes one export named `LoadLibrary` forwarded to `kernel32.LoadLibrary`, and the comments document the original toolchain recipe used to make the sample. Integration is `llvm-readobj --coff-exports` handling of forwarder RVAs rather than ordinary code RVAs.
