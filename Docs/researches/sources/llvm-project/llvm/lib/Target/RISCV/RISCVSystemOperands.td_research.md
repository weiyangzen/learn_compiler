# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVSystemOperands.td

Source group: `group-006576-f8f565473046`
Grouped report: `Docs/researches/groups/group-006576-f8f565473046_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVSystemOperands.td`
Purpose: declarative database of symbolic system operands, primarily CSRs, for assembly/parsing/encoding support.

Important symbols/configuration: `SysReg` records define `Name`, `EnumName`, `Encoding`, feature requirements, RV32-only flag, alternate-name flag, and deprecated-name flag. `SysRegsList` builds a searchable table keyed by encoding; `SysRegEncodings` builds an enum keyed by normalized names; `lookupSysRegByName` builds a name index. The file then enumerates standard privileged/unprivileged CSRs plus many vendor CSRs gated by `FeaturesRequired`.

Dependencies: uses `llvm/TableGen/SearchableTable.td` generic table/index machinery. Consumers are generated from TableGen and likely used by assembler/parser/disassembler logic.

Integration role: this file is the source of truth for accepted CSR spellings, encodings, aliases, and feature gating. Vendor names with dots are normalized for enum generation via `EnumName = !subst(".", "_", name)`.

Risks: duplicate encodings are intentional for alt/deprecated names, so consumers must interpret `isAltName`/`isDeprecatedName` correctly. The feature-gated vendor ranges are large; mistakes here can create assembler acceptance/rejection mismatches. Some loops generate many related CSRs, making off-by-one errors expensive.

Study notes: the TableGen searchable-table pattern is the key takeaway. This file is also a compact map of which vendor CSR namespaces LLVM recognizes (`sf.*`, `qc.*`, `aif.*`) and how those are feature-scoped.
