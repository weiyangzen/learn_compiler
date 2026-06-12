# Research: sources/rust/compiler/rustc_mir_build/src/builder/custom/parse.rs

## Purpose

`parse.rs` is the structural parser for Rust's custom MIR syntax after it has been represented as THIR. It strips unimportant scope wrappers, recognizes the nested body shape expected by custom MIR, declares locals and basic blocks, records debug info, and turns each block expression into `BasicBlockData`.

## Important APIs and Data Structures

- `parse_by_kind!` is the central matching macro. It preparses an `ExprId`, logs the attempted parse, matches either raw `ExprKind` patterns or diagnostic-item calls/variants, and emits a contextual `ParseError` on failure.
- `ParseCtxt::parse_args` maps THIR parameter bindings to MIR `LocalDecl`s and fills `local_map`.
- `ParseCtxt::parse_body` expects four nested THIR blocks: basic-block declarations, local declarations, debug info, and block definitions.
- Helper methods include `preparse`, `statement_as_expr`, `parse_block_decls`, `parse_basic_block_decl`, `parse_local_decls`, `parse_debuginfo`, `parse_let_statement`, `parse_var`, and `parse_block_def`.
- MIR objects built here include `BasicBlockData`, `LocalDecl`, `Statement`, `Terminator`, `SourceInfo`, and `VarDebugInfo`.

## Control Flow

The parser first normalizes an expression by recursively skipping `ExprKind::Scope`. `parse_body` then unwraps the expected block nesting in order. Basic-block `let` declarations create `BasicBlockData` entries and record whether each block is normal or cleanup. Local declarations bind the first local to `Local::ZERO` for the return place and push the rest into `body.local_decls`.

Debug-info statements must be expression statements calling the `mir_debuginfo` diagnostic item with a string name and operand. Block definitions are parsed in declaration order; each statement in the block is converted by `parse_statement`, and the trailing block expression is required to parse as a terminator.

## Dependencies

This file depends on THIR node kinds (`ExprKind`, `StmtKind`, `PatKind`), MIR construction types from `rustc_middle::mir`, type information from `rustc_middle::ty`, index slices for parameters, spans, and the `ParseCtxt`/`PResult`/`ParseError` definitions from the parent custom builder module. It delegates instruction-level parsing to `custom/parse/instruction.rs`.

## Integration Points

The custom MIR entry point uses this parser to populate the MIR body that later MIR passes consume. `parse_by_kind!` is shared with `instruction.rs`, making diagnostic-item recognition consistent for structural and instruction parsing. The maps filled here (`local_map`, `block_map`) are later read by operand, place, statement, and terminator parsers.

## Risks

The expected custom MIR body shape is rigid: missing nested block expressions, non-binding patterns, or non-expression statements in block definitions become parse errors or, for the first local declaration, can panic through `unwrap`. Block definitions are assigned by index to already-declared blocks, so declaration/definition order must stay aligned. Debug info accepts only string literal names and converts copied/moved operands to place or const debug contents.

## Test/Build Signals

Useful signals are custom MIR UI tests that declare normal and cleanup blocks, locals, return locals, debug info, and complete block terminators. Build failures should appear if THIR `ExprKind`, `StmtKind`, `BasicBlockData`, `VarDebugInfo`, or diagnostic-item names change. Runtime test failures would likely show as parse errors saying which item was expected or as malformed MIR from block/local map mismatches.
