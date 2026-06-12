# Research: sources/rust/src/tools/clippy/lintcheck/src/recursive.rs

## Purpose
This file provides recursive dependency linting server and driver protocol. It is part of the listed Clippy subset and defines behavior that other files in this work item exercise through cargo, compiletest, or lintcheck flows. The file has 129 line(s), so changes should be reviewed in proportion to whether it is executable code, declarative configuration, or a compact fixture.

## Important APIs/Data Structures
Detected Rust declarations include `fn serialize_line`, `fn deserialize_line`, `fn process_stream`, `fn spawn`, `fn warnings`, `struct DriverInfo`, `struct LintcheckServer`.

## Control Flow
a line-oriented TCP protocol coordinates driver and server decisions.

## Dependencies
The file imports `use crate::ClippyWarning`, `use crate::input::RecursiveOptions`, `use std::collections::HashSet`, `use std::io::{BufRead, BufReader, Read, Write}`, `use std::net::{SocketAddr, TcpListener, TcpStream}`, `use std::sync::{Arc, Mutex}`, `use std::thread`, `use cargo_metadata::diagnostic::Diagnostic`, among others.

## Integration Points
Integrated by the lintcheck binary, its CI configuration, and the crate-source manifests used to run Clippy across external crates.

## Risks
panic-prone `unwrap`/`expect` calls are acceptable in many tests/tools but can obscure setup failures.

## Test/Build Signals
Signals come from building/running the lintcheck crate, invoking its subcommands, and comparing generated lintcheck logs in text, markdown, or JSON formats.
