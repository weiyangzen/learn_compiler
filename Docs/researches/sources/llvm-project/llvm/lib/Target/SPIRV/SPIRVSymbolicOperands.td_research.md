# Research: sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVSymbolicOperands.td

Source group: `group-006585-93e6c6d16243`
Grouped report: `Docs/researches/groups/group-006585-93e6c6d16243_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVSymbolicOperands.td`
Purpose: declarative SPIR-V operand database for TableGen. It defines the shared `SymbolicOperand` record shape, searchable tables (`SymbolicOperands`, `ExtensionEntries`, `CapabilityEntries`, `EnvironmentEntries`), and the multiclass pattern `SymbolicOperandWithRequirements` that emits the operand plus its extension/capability/environment requirements. The file then instantiates most core SPIR-V enums and bitmasks visible here: extensions, capabilities, source language, storage class, decorations, builtins, memory semantics/operands, cooperative matrix operands, spec-constant opcodes, and related categories.

Important symbols/configuration: `OperandCategory` is the top-level discriminator; the primary generated lookup is `lookupSymbolicOperandByCategoryAndValue`, with secondary indexes by category and by `(category,mnemonic)`. Requirement encoding is asymmetric by design: at most one required extension per symbolic operand (`assert !le(!size(reqExtensions), 1)`), but multiple capabilities/environments are allowed and are expected to be emitted as consecutive table rows. Version gates are present on the schema (`MinVersion`, `MaxVersion`) and populated selectively, especially for newer capabilities and decorations.

Dependencies/integration role: it includes `llvm/TableGen/SearchableTable.td`, so this file is a codegen source for C++ lookup helpers used by the backend’s text/binary emission and validation logic. The enum classes also inherit `Operand<i32>` where needed, exposing printable/serializable enums to generated code. The hard-coded extension/capability relationships here are the backend’s source of truth for availability checks.

Risks/study notes: this is a large hand-maintained table, so copy/paste drift is the main hazard. Visible examples worth checking are `reqCabaility` in `CapabilityEntry`, `UnsigendInt32` in `ImageChannelDataType`, and a more serious-looking inconsistency where `PackedVectorFormatsOperand` defines `def NAME : BuiltIn<NAME, value>;` instead of `PackedVectorFormats<...>`. When studying behavior elsewhere, treat this file as the canonical mapping for addressable symbolic IDs, mnemonics, and requirement metadata.
