# Research: sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVCommandLine.cpp

Source group: `group-006580-9a4748bfdfb6`
Grouped report: `Docs/researches/groups/group-006580-9a4748bfdfb6_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVCommandLine.cpp`
- Purpose: implements command-line parsing and validation for SPIR-V extension enable/disable controls.
- Important symbols/configuration:
  - `SPIRVExtensionMap` is the authoritative string-to-enum table for supported CLI-visible extensions.
  - `SPIRVExtensionsParser::DisabledExtensions` is a static cross-parse accumulator of explicitly disabled extensions.
  - `parse(...)` accepts comma-separated tokens, supports `+ext`, `-ext`, `all`, and a special `KHR` shorthand for all `SPV_KHR_*` extensions.
  - `checkExtensions(...)` validates plain string lists into `ExtensionSet`.
  - `getValidExtensions(const Triple &)` filters the extension map by target environment using `getSymbolicOperandAllowedEnvironments(...)` and the disabled set.
- Dependencies: SPIR-V base info (`ExtensionSet`, symbolic operand metadata), LLVM ADTs, `Triple`, command-line parsing.
- Integration role: frontend/backend configuration layer that determines which optional SPIR-V extensions the backend may emit for the chosen environment.
- Risks:
  - `DisabledExtensions` is static global state, so parse ordering matters.
  - The map contains a duplicated `"SPV_INTEL_int4"` entry in the visible source.
  - `all`/`KHR` expansion works by table iteration, so the map is the single source of truth.
- Study notes: separate “allowed by CLI” from “valid for target environment”; both affect the final enabled set.
