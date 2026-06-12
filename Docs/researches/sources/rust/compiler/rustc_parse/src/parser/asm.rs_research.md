# Research: sources/rust/compiler/rustc_parse/src/parser/asm.rs

## Purpose

This file parses syntactic arguments for Rust assembly macros such as `asm!` and related macro forms. It recognizes template strings, operands, named operands, options, clobber ABI declarations, and attributes on asm arguments, but leaves semantic validation to later compiler stages.

## Important APIs and Data Structures

- `AsmArg` stores one parsed asm argument with `kind`, unattached `attributes`, and `span`.
- `AsmArgKind` distinguishes `Template`, `Operand`, `Options`, and `ClobberAbi`.
- `AsmOption` stores an option symbol, its bitset value, span, and span including a following comma for removal suggestions.
- `AsmAttrVec` wraps attributes on asm arguments and implements `ast::HasAttrs` and `ast::HasTokens`.
- `parse_asm_args(p, sp, asm_macro)` is the public parser entry point used by rustfmt and parser callers.
- `parse_asm_operand` recognizes `in`, `out`, `lateout`, `inout`, `inlateout`, `label`, `const`, and `sym`.
- `parse_options`, `parse_clobber_abi`, and `parse_reg` parse the corresponding nested syntactic forms.

## Control Flow

`parse_asm_args` rejects empty input, parses outer attributes plus the first template expression, then loops over comma-separated arguments until EOF. A trailing comma is accepted. After each comma it parses attributes, then tries `clobber_abi`, `options`, an optional `name =` prefix, a supported operand, or an additional template string while templates are still allowed.

`allow_templates` starts true and becomes false once options, clobber ABI, named operands, or operands appear. This enforces that extra template strings occur only at the front of the argument list. Non-literal template expressions are allowed only for string literals, raw strings, or macro calls; other expressions produce an `AsmExpectedOther` diagnostic.

`parse_asm_operand` parses register classes or explicit registers with `parse_reg`, then parses the operand expression or block depending on the keyword. `sym` requires the expression to be a path and converts it into `InlineAsmSym`. `const` parses an anonymous const expression. `eat_operand_keyword` rejects operand forms that are unsupported by the current asm macro while producing macro-specific diagnostics.

`parse_options` loops over a fixed list of supported option keywords, records the corresponding `InlineAsmOptions` bit, accepts trailing commas, and uses `eat_keyword_noexpect` for unsupported options so diagnostics can be more specific later. `parse_clobber_abi` requires at least one string literal. `parse_reg` accepts an identifier register class or string-literal explicit register inside parentheses.

## Dependencies

- `rustc_ast` supplies `AsmMacro`, `InlineAsmOperand`, `InlineAsmOptions`, register representations, expressions, and attribute traits.
- `rustc_span::{Span, Symbol, kw}` provides spans and keyword symbols.
- Parser infrastructure imports `ExpKeywordPair`, `ForceCollect`, `Trailing`, `UsePreAttrPos`, `IdentIsRaw`, and token/expect helpers.
- `crate::errors` defines asm-specific diagnostics such as unsupported operands, underscore input, missing template, expected comma, expected register, and expected string literal.

## Integration Points

This module plugs into macro parsing for `asm!`-style invocations and produces AST-level inline assembly operand structures. `AsmAttrVec::parse` uses `parse_outer_attributes` and `collect_tokens`, so attributes on asm arguments participate in token-capture behavior. The parser output is syntactic and is expected to be validated by later inline-assembly semantic checks.

## Risks

- `allow_templates` ordering is critical; loosening it can accept ambiguous asm argument layouts.
- Unsupported operand handling depends on the current `AsmMacro`; using ordinary `eat_keyword` would produce less accurate diagnostics.
- `sym` only accepts path expressions at parse time. Any expansion or expression form outside that shape must be rejected here.
- `parse_options` records duplicate options without local deduplication; semantic layers likely handle conflicts.
- Attribute token collection for `AsmAttrVec` deliberately has no tokens of its own, so misuse could lose token preservation if expectations change.

## Test and Build Signals

No tests are defined in this file. Build coverage comes from compiling against `InlineAsmOptions::COUNT`, AST operand constructors, and parser helper signatures. UI and parser tests should cover empty asm invocations, missing commas, template ordering, named operands, each operand kind, unsupported operands in non-inline asm macros, options with trailing commas, empty and non-string `clobber_abi`, register parsing, and attributes on asm arguments.
