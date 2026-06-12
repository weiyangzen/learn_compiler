# Research: sources/rust/compiler/rustc_attr_parsing/src/attributes/debugger.rs

## Purpose
This file parses `debugger_visualizer` attributes that attach debugger-specific visualizer files to modules or crates.

## Important APIs and Data Structures
`DebuggerViualizerParser` implements `CombineAttributeParser` for `sym::debugger_visualizer`. It produces `AttributeKind::DebuggerVisualizer` containing `DebugVisualizer` records with a span, `DebuggerVisualizerType`, and file path symbol.

## Control Flow
`extend` requires a single-element list, then a name-value entry. The key must be `natvis_file` or `gdb_script_file`, selecting Natvis or GDB pretty-printer type. The value must be a string literal path. Invalid keys produce an expected-specific-argument diagnostic.

## Dependencies
The file depends on `rustc_hir::attrs::{DebugVisualizer, DebuggerVisualizerType}` and the attribute parser prelude.

## Integration Points
Allowed targets are modules and crates. Parsed visualizer entries are combined across repeated attributes and later consumed by metadata/debug-info tooling that embeds or makes debugger visualizer files available.

## Risks
The parser validates only the attribute syntax and key, not file existence, path normalization, or debugger-specific file contents. The struct name is spelled `DebuggerViualizerParser` in this source, so external references must match that spelling.

## Test/Build Signals
Tests should cover natvis and GDB forms, invalid keys, non-string values, multi-element lists, wrong targets, repeated attributes, and downstream handling of nonexistent files.
