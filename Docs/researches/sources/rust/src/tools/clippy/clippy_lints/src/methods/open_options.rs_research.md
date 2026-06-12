# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/open_options.rs

## Purpose
This helper implements `NONSENSICAL_OPEN_OPTIONS` and `SUSPICIOUS_OPEN_OPTIONS` checks for `OpenOptions` builder chains. It detects duplicate options, contradictory combinations such as read plus truncate without write, append plus truncate, and `create(true)` without explicit truncate or append behavior.

## Important APIs/Data Structures
- `check(cx, e, recv)` is called for `.open(...)`.
- `is_open_options` recognizes `std::fs::OpenOptions` and Tokio open-options types.
- `Argument` records whether an option argument is a known boolean or unknown.
- `OpenOption` enumerates `Append`, `Create`, `CreateNew`, `Read`, `Truncate`, and `Write`.
- `get_open_options` recursively walks the builder chain and collects `(OpenOption, Argument, Span)`.
- `check_open_options` analyzes collected settings and emits lints.

## Control Flow
The entry point resolves the `.open` method, obtains the associated impl type, and proceeds only for recognized open-options builders. `get_open_options` walks backward through chained method calls, recording recognized options and their boolean literal values where possible. It stops successfully at recognized `OpenOptions::new`/file-options constructors, including Tokio paths. If it sees a trait method in the chain, it returns `false` to avoid extension-trait false positives.

`check_open_options` first detects repeated option setters via a hash map. It then lints impossible or suspicious combinations: read plus truncate without write, append plus truncate, and `create(true)` with no truncate and no append. The suspicious-create diagnostic suggests adding `.truncate(true)` and includes help text for alternatives.

## Dependencies
The module depends on `MaybeDef`, Clippy path matching for Tokio and file-options constructors, diagnostic helpers, HIR method/call/literal forms, `FxHashMap`, rustc type APIs, and spans for precise diagnostics.

## Integration Points
`mod.rs` invokes this helper from the `.open(_)` method branch. The helper then owns the rest of the builder-chain analysis and emits either `NONSENSICAL_OPEN_OPTIONS` or `SUSPICIOUS_OPEN_OPTIONS`.

## Risks
Unknown non-literal boolean arguments are tracked as `Unknown`, so some suspicious combinations are intentionally not diagnosed. Returning `false` on trait methods avoids false positives from extension traits but can skip real issues in chains containing trait-provided helpers. Recognizing Tokio options depends on Clippy path constants staying current.

## Test/Build Signals
Tests should cover standard and Tokio builders, duplicate setters, read/truncate/write combinations, append/truncate, create without truncate, create with append, unknown boolean arguments, extension-trait methods, and constructor recognition. Build signals include path constant resolution and type diagnostic item availability.

