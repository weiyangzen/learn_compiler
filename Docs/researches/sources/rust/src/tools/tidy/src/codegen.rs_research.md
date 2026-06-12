# Research: sources/rust/src/tools/tidy/src/codegen.rs

## Purpose

This tidy check enforces codegen backend TODO policy by rejecting `TODO` comments in selected codegen backend repositories, where persistent notes should use `FIXME` instead.

## Important APIs and Data Structures

Important APIs are `check`, `is_codegen_repo_path`, and `has_supported_extension`. Constants list codegen repository paths and file extensions to scan.

## Control Flow

`check` walks the provided path, skips editor temp files and unsupported file types, filters to paths under `compiler/rustc_codegen_cranelift` or `compiler/rustc_codegen_gcc`, then reports any line whose trimmed text contains `TODO`.

## Dependencies

Dependencies are `crate::walk`, `crate::diagnostics`, `Path` ancestor checks, file extensions, and supported text file types.

## Integration Points

It integrates with tidy policy for codegen-only trees and helps keep merge-blocking TODOs out of long-lived backend code.

## Risks

Risks include broad substring matching that can flag non-comment text, missing extensions for new text file types, and path matching depending on ancestor layout.

## Test and Build Signals

Signals are tidy diagnostics with file and line number when `TODO` appears in codegen repos. A clean tidy run indicates no policy violations in scanned file types.
