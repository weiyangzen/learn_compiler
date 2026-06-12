# Research: sources/rust/src/tools/clippy/.github/ISSUE_TEMPLATE/ice.yml

## Purpose

This issue form is for Clippy internal compiler errors. It applies `C-bug` and `I-ICE` labels and asks for a summary, compiler version, and backtrace/error output.

## Important APIs and Data Structures

The body contains markdown guidance, required `problem`, `version`, and `error` textareas. The error field pre-populates a collapsible details block for a backtrace.

## Control Flow

GitHub presents the form, enforces the summary, and creates a labeled issue. The form nudges users to set `RUST_BACKTRACE=1` and provide a minimized example or affected crate.

## Dependencies

It depends on GitHub issue forms, Clippy labels, Rust backtrace environment behavior, and external minimization guidance linked in the summary description.

## Integration Points

ICE reports feed high-priority stability work and can become regression tests in Clippy's UI suite. Version data links the failure to a specific rustc/Clippy toolchain.

## Risks

Backtraces can be large or omitted, and examples may not be minimized. The linked minimization article and placeholder wording need to remain accessible and understandable.

## Test and Build Signals

Signals include valid form rendering, automatic ICE labeling, and submitted issues containing version plus backtrace data sufficient for reproduction.
