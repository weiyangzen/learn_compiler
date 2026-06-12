# Research: sources/rust/compiler/rustc_codegen_cranelift/src/debuginfo/line_info.rs

## Purpose
This module generates DWARF `.debug_line` information. It maps rustc spans and source files to gimli file IDs and turns Cranelift machine source locations into line-program rows.

## Important APIs and Data Structures
- `split_path_dir_and_file` and `osstr_as_utf8_bytes` efficiently decompose source paths for line-table entries.
- `make_file_info` attaches MD5 hashes and optionally embedded source text.
- `DebugContext::get_span_loc` resolves a `Span` to `(FileId, line, column)`.
- `DebugContext::add_source_file` caches and registers source files in the line program.
- `FunctionDebugContext::add_dbg_loc` converts source locations into compact Cranelift `SourceLoc`s.
- `FunctionDebugContext::create_debug_lines` emits line rows for compiled machine source ranges.

## Control Flow
Span lookup collapses hygiene through the enclosing function span, then asks the source map for line/column data. Source files are cached by stable ID and hash. Real paths are remapped for debuginfo, split into directory and filename, and registered with optional MD5/source metadata; synthetic filenames use a default directory. When finalizing a function, the line program begins a sequence at the function symbol, walks sorted Cranelift machine source locations, emits rows for explicit or default function locations, ends the sequence, and returns the function size.

## Dependencies
The file depends on rustc source-map/span types, gimli line-program writers, Cranelift `MachSrcLoc` and code offsets, and local debuginfo address helpers.

## Integration Points
`FunctionCx::set_debug_loc` calls `DebugContext::get_span_loc` and `FunctionDebugContext::add_dbg_loc` during MIR lowering. `FunctionDebugContext::finalize` in `debuginfo/mod.rs` calls `create_debug_lines` after machine code is available.

## Risks
Line tables depend on source remapping, hygiene collapsing, and source availability. Embedding source can force loading external source. File hash flags must stay consistent across line-program files. Empty functions assert nonzero compiled size.

## Test/Build Signals
Use debuginfo tests that inspect breakpoints, stepping, remapped paths, embedded source, macro/hygiene spans, and anonymous sources. Invalid line tables or bad stepping behavior are primary signals.
