# Research: sources/rustfmt/src/rewrite.rs

## Purpose
This file defines the central rewrite abstraction and the shared formatting context passed through rustfmt's AST rewriting code.

## Important APIs/Data Structures
`Rewrite` is the trait for converting an AST-like node into text under a `Shape`. `RewriteResult` aliases `Result<String, RewriteError>`. `RewriteError` covers skipped formatting, width overflow, macro failure, and unknown failures. `RewriteErrorExt` converts `Option` into typed errors. `RewriteContext` stores parse session, config, snippet provider, mutable formatting flags, report, skip context, and skipped ranges.

## Control Flow
Implementers usually override `rewrite`; `rewrite_result` wraps `None` as `Unknown` unless specialized. `RewriteContext` provides snippet access, max-width budgeting, block-indent decisions, macro-entry guards, and boolean state accessors. `InsideMacroGuard` restores the previous macro state on drop.

## Dependencies
It depends on config, parse session, shape, skip context, snippet provider, format report, spans, and standard interior-mutability types.

## Integration Points
Almost every formatter module consumes `RewriteContext` and implements `Rewrite`. Macro formatting uses `enter_macro` and macro-specific error kinds. List/overflow/pair formatting use `RewriteErrorExt` for width and fallback handling.

## Risks
The context contains shared `Cell` and `Rc` state, so nested formatting must restore temporary flags correctly. `snippet` unwraps, assuming spans are valid. Overuse of `Unknown` can hide actionable formatting failure causes.

## Test/Build Signals
No local tests are present. Build signals are broad: trait implementations across the formatter, macro nesting behavior, skipped range tracking, width errors, and block-vs-visual indentation decisions.
