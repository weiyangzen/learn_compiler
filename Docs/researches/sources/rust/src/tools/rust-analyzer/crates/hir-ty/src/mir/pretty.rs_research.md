# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/mir/pretty.rs

## Purpose

This file pretty-prints rust-analyzer MIR bodies into a readable text form for debugging, tests, and diagnostics. It renders body headers, locals, basic blocks, statements, terminators, places, operands, rvalues, and nested closure MIR.

## Important APIs/Data Structures

- `MirBody::pretty_print(db, display_target)` is the main API and returns a `String`.
- `MirBody::dbg` wraps the pretty-printed string in a custom `Debug` implementation for readable `dbg!` output.
- `MirPrettyCtx` stores the MIR body, HIR expression store, database, output buffer, indentation, local-to-binding map, and display target.
- `LocalName` renders locals as binding-derived names or `_N`.
- Rendering helpers include `locals`, `blocks`, `place`, `operand`, `rvalue`, `operand_list`, and `hir_display`.

## Control Flow

Pretty-printing creates a context from the MIR body and expression store, writes a body header based on the owner kind, opens a block, prints all local declarations, then prints each basic block with its statements and terminator. After the main body, it recursively prints MIR for closures recorded in `body.closures`.

Statements are rendered as assignments, storage live/dead, fake reads, deinit, or nop. Common terminators receive structured output: `goto`, `switch`, and `Call`; less-specialized terminators fall back to debug formatting. Places are rendered recursively so projections appear in source-like order, including deref, struct/enum fields, tuple fields, closure fields, and indexes.

## Dependencies

- Depends on `MirBody`, `Place`, `Operand`, `Rvalue`, statement and terminator kinds from the MIR module.
- Uses HIR signatures and lookups to print function/static/const/enum variant headers.
- Uses `ExpressionStore` to map local ids back to binding names.
- Uses `HirDisplay` and `DisplayTarget` for type, const, and name formatting.
- Fetches closure bodies through `db.mir_body_for_closure`.

## Integration Points

- Main debugging interface for MIR lowering, borrow checking, monomorphization, and interpreter investigation.
- Closure printing connects parent MIR bodies with nested closure MIR queries.
- Test snapshots or manual debugging can compare pretty output against expected block/statement structure.
- Error comments are emitted when a nested closure body cannot be lowered.

## Risks

- Some terminators are printed with generic debug formatting, so output can be less stable or less readable for uncommon terminators.
- Move and copy operands are intentionally printed the same, which can hide ownership distinctions during debugging.
- Recursive closure printing triggers additional MIR queries and can surface unrelated closure-lowering errors.
- Local names depend on the local-to-binding map and may be ambiguous when multiple locals share the same binding name suffix pattern.
- Formatting is diagnostic, not a lossless serialization format.

## Test/Build Signals

- Calling `MirBody::pretty_print` should produce a complete body with locals and every basic block.
- `MirBody::dbg` should render multiline MIR cleanly in debug contexts.
- Pretty output is useful when MIR lowering tests or interpreter tests fail, especially for control-flow and projection issues.
