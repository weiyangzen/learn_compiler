# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrFormatsXAIF.td

Source group: `group-006565-d82b6f9f487e`
Grouped report: `Docs/researches/groups/group-006565-d82b6f9f487e_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrFormatsXAIF.td`
- Purpose: TableGen encoding templates for AI Foundry ET extension instructions, formerly Esperanto ET-SoC-1 Minion extensions.
- Important symbols: alias `defvar` opcode bindings to custom/base opcode slots, and format classes `RVInstET1` through `RVInstET14`.
- Encoding model: all records use `InstFormatOther`, reflecting extension-specific layouts that do not fit standard R/I/S/etc. Several formats multiplex immediates and operand fields in unusual ways, e.g. split immediates across funct/rs slots or custom fixed bit patterns.
- Dependencies: relies on `RISCVOpcode` records from `RISCVInstrFormats.td`; comments point to external ISA documentation for the full semantic contract.
- Integration role: provides reusable format skeletons for defining proprietary/nonstandard instructions while keeping the base backend’s encoding infrastructure intact.
- Risks: these encodings depend on external specification details not present here, so maintenance requires careful cross-checking. Using `InstFormatOther` means generic emitter/decoder logic cannot infer much beyond the raw `Inst` layout.
- Study notes: this file is format-only. The meaningful structure is the variety of packing schemes; it shows how the backend accommodates vendor extensions that do not resemble standard RISC-V formats.
