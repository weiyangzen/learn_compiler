# Research: sources/rust/src/tools/rust-analyzer/crates/hir-def/src/expr_store/lower/asm.rs

## Purpose

This file lowers Rust inline assembly syntax (`asm!`, `global_asm!`, and `naked_asm!` as represented by `ast::AsmExpr`) into `hir::Expr::InlineAsm`. It extracts operands, clobber ABIs, options, assembly kind, and template-to-operand capture mappings for IDE source mapping.

## Important APIs/Data Structures

- `ExprCollector::lower_inline_asm(asm, syntax_ptr) -> ExprId` is the sole entry point.
- `InlineAsm` stores lowered operands, option flags, and `InlineAsmKind`.
- `AsmOperand` variants represent `in`, `out`, `lateout`, `inout`, `inlateout`, split in/out, labels, const expressions, and symbols.
- `InlineAsmRegOrRegClass` distinguishes explicit string registers from register classes.
- `AsmOptions` is a bitflag set built from parsed option tokens such as `nomem`, `pure`, `raw`, `att_syntax`, and `may_unwind`.
- Local maps `named_args`, `named_pos`, and `reg_args` track how format placeholders in the template map to operands.

## Control Flow

The lowering pass first iterates over `asm.asm_pieces()`. Clobber ABI pieces intern their ABI strings into an ordered set. Option pieces update `AsmOptions`. Operand pieces lower their optional name, direction specifier, register/register class, and expression payload.

Register operands share a local `lower_reg` closure. String registers are recorded in `reg_args` because they are excluded from positional template operand mapping; name refs become register classes. Direction specifiers determine the final HIR operand:

- `in` collects an input expression.
- `out` and `lateout` collect an optional output expression, ignoring `_`.
- `inout` and `inlateout` either produce a single `InOut` operand or a `SplitInOut` operand when `=>` is present.
- `label` lowers a block expression.
- `const` lowers an expression.
- `sym` lowers a path through `ExprCollector::lower_path`.

After operands are collected, template strings are parsed unless the `raw` option is set. Each template expression is expanded to a string by `expand_macros_to_string`, then parsed with `rustc_parse_format::Parser` in `InlineAsm` mode. Placeholder positions are matched to positional or named operands, excluding named-position conflicts and explicit register arguments, and recorded as capture mappings. Finally the function allocates `Expr::InlineAsm` and stores `asm_to_captures` in the expression store template map.

## Dependencies

The file depends on `syntax::ast` assembly node types, token kinds, and string utilities; `rustc_parse_format` for inline assembly template parsing; `hir_expand::name::Name` and `intern::Symbol` for stable names; `rustc_hash` maps/sets; and HIR assembly types from `crate::hir`.

It uses `ExprCollector` helpers from `lower.rs` for expression, block, path, macro-to-string, and allocation work.

## Integration Points

`lower.rs` delegates `ast::Expr::AsmExpr` directly to this file. The resulting `Expr::InlineAsm` participates in normal body HIR and type inference. Template mappings integrate with `ExpressionStoreBuilder.template_map.asm_to_captures`, allowing source-aware features to connect template placeholders back to operand expressions.

Symbol operands integrate with path lowering and therefore with name resolution. Label operands integrate with block lowering. Const and register operands integrate with ordinary expression lowering.

## Risks

Assembly syntax is token- and parser-sensitive. Incorrect filtering of `_` outputs, named operands, explicit register operands, or `raw` templates can create wrong source mappings or infer expressions that rustc would ignore. Template parsing uses byte ranges only when the template is a direct literal; macro-expanded strings intentionally lack direct literal spans, so source mapping must preserve that distinction.

The function silently skips malformed pieces with `continue`; this is useful for incomplete code but can hide missing coverage if syntax variants change. Option token matching has a fallback that ignores unknown tokens, so new options require explicit handling.

## Test/Build Signals

Good test signals include fixtures for all asm operand directions, named and positional placeholders, explicit string registers, register classes, `_` outputs, `sym` paths, `const` operands, labels, `options(raw)`, macro-expanded templates, `global_asm!`, and `naked_asm!`. Build signals should include the rust-analyzer `hir-def` crate because this file depends on current syntax AST assembly shapes and HIR assembly enums.
