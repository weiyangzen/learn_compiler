# Research: sources/llvm-project/llvm/test/TableGen/GlobalISelCombinerEmitter/pattern-errors.td

Source group: `group-006989-4ad8a5d7d638`
Grouped report: `Docs/researches/groups/group-006989-4ad8a5d7d638_research.md`

## `sources/llvm-project/llvm/test/TableGen/GlobalISelCombinerEmitter/pattern-errors.td`
Purpose: broad negative suite for `GICombineRule` parsing and validation. It checks missing roots, misleading apply roots, illegal C++ roots, bad operand counts, multiple defs, unreachable patterns, illegal `wip_match_opcode` usage, invalid immediate syntax, typed/untyped new regs, named-immediate misuse, MIFlags misuse, mixed C++/pattern applies, match-data restrictions, and malformed `combine` shorthands. Role: this is the main semantic firewall for the combiner DSL. Study note: if a combiner rule fails unexpectedly, this file is the best visible catalog of intended parser/emitter diagnostics.
