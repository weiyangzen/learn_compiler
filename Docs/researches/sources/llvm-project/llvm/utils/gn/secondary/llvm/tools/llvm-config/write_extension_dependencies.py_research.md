# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/tools/llvm-config/write_extension_dependencies.py

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/tools/llvm-config/write_extension_dependencies.py`
Purpose: stub generator for `ExtensionDependencies.inc`. Key symbols: writes a fixed empty `std::array<ExtensionDescriptor, 0> AvailableExtensions{}` with one required-libraries slot in the struct definition. Dependencies: Python stdlib only. Integration: matches GN’s current no-extension/plugin-support posture. Risks/study: misspelling in docstring (`ExtensionDepencencies`) is harmless but signals this is a very small shim, not full CMake parity.
