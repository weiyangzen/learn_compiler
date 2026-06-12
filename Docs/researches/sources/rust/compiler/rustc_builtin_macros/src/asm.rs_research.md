# Research: sources/rust/compiler/rustc_builtin_macros/src/asm.rs

## Purpose

This file implements parsing, validation, and AST expansion for built-in assembly macros: `asm!`, `naked_asm!`, and `global_asm!`. It turns token streams into validated inline assembly AST nodes, checks operand ordering and option compatibility, parses template placeholders, emits diagnostics and lints, and returns expression, statement, or item macro results depending on the macro form.

## Important APIs/data structures

- `ValidatedAsmArgs` stores template expressions, operands with spans, named operand positions, explicit-register operand positions, clobber ABIs, options, and option spans.
- `MacGlobalAsm` adapts a generated global assembly AST item into `MacResult` item or statement output.
- `parse_args` invokes the parser and then `validate_asm_args`.
- `validate_asm_args` checks cfg-filtered arguments, supported attributes, operand ordering, duplicate names, option support/duplicates, mutually exclusive options, pure/noreturn/output constraints, labels, and clobber ABI restrictions.
- `expand_preparsed_asm` converts validated arguments into `ast::InlineAsm`, parses format-like template placeholders, tracks operand use, records line spans, and emits unused-operand diagnostics.
- `expand_asm`, `expand_naked_asm`, and `expand_global_asm` are macro expander entry points.

## Control flow

Each public expander calls `parse_args` with its `AsmMacro` flavor. Parsing produces raw `AsmArg` values; validation strips cfg-disabled arguments, validates attributes and argument order, accumulates operands/options/clobbers, and emits or returns diagnostics for combinations that later phases cannot safely handle. If validation succeeds, expansion parses each template string unless `options(raw)` is present.

Template expansion converts string literals or macro-expanded strings into `InlineAsmTemplatePiece` values. It inserts newlines between multiple templates, tracks raw snippets and line spans, lints `.intel_syntax` and `.att_syntax` on x86/x86_64, resolves positional and named operands, rejects template references to named operands by position or explicit-register operands, validates format modifiers, marks operands as used, and reports unused operands with comment suggestions. The result is wrapped as an inline asm expression for `asm!`/`naked_asm!` or a `GlobalAsm` item for `global_asm!`.

## Dependencies

The file depends on rustc AST token streams, inline assembly AST types, macro expansion APIs, parser support from `rustc_parse::parser::asm`, format parsing from `rustc_parse_format`, diagnostics, lint buffering, target inline-assembly architecture data, spans, symbols, `FxHashMap`, `FxIndexMap`, `GrowableBitSet`, `smallvec`, and local `errors` plus expression-to-string utilities.

## Integration points

The output `ast::InlineAsm` is consumed by later AST lowering, type checking, MIR construction, and backend assembly handling. The file is the front-end gatekeeper for macro-specific differences: `global_asm!` and `naked_asm!` reject `clobber_abi`, while `asm!` can allow it subject to output register restrictions. It also integrates with cfg stripping during expansion and with lint infrastructure for assembly style warnings.

## Risks

Assembly macros have many cross-cutting invariants. Option combinations such as `pure`, `nomem`, `readonly`, and `noreturn` must be rejected early to avoid invalid MIR or backend assumptions. Template span recovery is approximate for macro-call templates, so diagnostics can become less precise. Operand ordering rules interact with explicit registers and named arguments, and mistakes can either reject valid code or allow templates to reference operands incorrectly. Architecture-specific lints depend on session `asm_arch`. Raw mode bypasses format parsing, so downstream handling must preserve literal templates correctly.

## Test and Build Signals

Coverage should come from UI tests for inline assembly parsing, operand ordering, named and positional operands, explicit registers, clobber ABIs, option compatibility, `options(raw)`, unused operands, labels, `noreturn`, `pure`, target-specific lints, and `global_asm!` item expansion. Build coverage is provided by `rustc_builtin_macros`. There are no direct unit tests in this file.
