# Research: sources/rust/src/tools/clippy/clippy_lints/src/utils/author.rs

## Purpose
This utility implements the `Author` debug pass, which prints Rust/Clippy matcher code for HIR nodes annotated with `#[clippy::author]`. It helps lint authors bootstrap pattern-matching code.

## Important APIs/Data Structures
- Macro helpers `out!`, `bind!`, `opt_bind!`, `field!`, and `chain!` format generated matcher code.
- `Binding<T>` and `OptionPat<T>` carry generated variable names and values for display.
- `PrintVisitor` owns the late context, unique-name counters, and let-chain state.
- Many `PrintVisitor` methods emit checks for expressions, statements, patterns, literals, paths, bodies, closures, and HIR helper abstractions.

## Control Flow
The late pass checks items, impl items, trait items, arms, expressions, and statements. If a node has the `clippy::author` attribute, `check_node` creates a `PrintVisitor`, emits a chain of `if`/`&& let` conditions describing the node, and prints a placeholder lint body. The visitor recursively descends through recognized HIR shapes and uses rustc resolution to emit diagnostic-item, lang-item, or path-helper checks for non-local paths.

## Dependencies
The file depends on Clippy HIR helper abstractions, built-in attribute lookup, path resolution helpers, rustc HIR structures, literal kind metadata, diagnostic symbols, and formatting utilities from `itertools`.

## Integration Points
`Author` is registered as a no-diagnostic lint pass for developer tooling. It writes generated code to stdout during UI tests or local lint development rather than emitting diagnostics.

## Risks
The generated output is only a starting point and depends heavily on current HIR shapes. It can become stale when rustc renames HIR variants, changes desugarings, or adjusts helper abstractions.

## Test/Build Signals
Developer tests should annotate representative HIR nodes and compare generated stdout. Build signals are broad because this file references many HIR variants, literal kinds, closure/coroutine fields, and path-resolution APIs.
