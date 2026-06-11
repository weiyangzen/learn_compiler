# Research: sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVCommandLine.h

Source group: `group-006580-9a4748bfdfb6`
Grouped report: `Docs/researches/groups/group-006580-9a4748bfdfb6_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVCommandLine.h`
- Purpose: declares the custom command-line parser for SPIR-V extension sets.
- Important symbols/configuration:
  - `struct SPIRVExtensionsParser : public cl::parser<ExtensionSet>`
  - API: `parse`, `checkExtensions`, `getValidExtensions`.
  - Private static `DisabledExtensions` stores globally disabled extensions.
- Dependencies: `SPIRVBaseInfo.h`, LLVM command-line support, `Triple`.
- Integration role: header surface for CLI integration elsewhere in the backend/toolchain.
- Risks: static disabled-extension state is process-global, not parser-instance-local.
- Study notes: the header cleanly separates parsing, validation, and environment filtering responsibilities.
