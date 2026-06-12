# Research: sources/rust/src/tools/clippy/lintcheck/src/driver.rs

## Purpose
This file provides lintcheck recursive rustc wrapper used to intercept dependency builds. It is part of the listed Clippy subset and defines behavior that other files in this work item exercise through cargo, compiletest, or lintcheck flows. The file has 66 line(s), so changes should be reviewed in proportion to whether it is executable code, declarative configuration, or a compact fixture.

## Important APIs/Data Structures
Detected Rust declarations include `fn run_clippy`, `fn drive`.

## Control Flow
external commands are spawned, so environment variables, paths, and exit statuses govern success; a line-oriented TCP protocol coordinates driver and server decisions.

## Dependencies
The file imports `use crate::recursive::{DriverInfo, deserialize_line, serialize_line}`, `use std::io::{self, BufReader, Write}`, `use std::net::TcpStream`, `use std::process::{self, Command, Stdio}`, `use std::{env, mem}`.

## Integration Points
Integrated by the lintcheck binary, its CI configuration, and the crate-source manifests used to run Clippy across external crates.

## Risks
panic-prone `unwrap`/`expect` calls are acceptable in many tests/tools but can obscure setup failures; command execution depends on local toolchain paths and environment variables.

## Test/Build Signals
Signals come from building/running the lintcheck crate, invoking its subcommands, and comparing generated lintcheck logs in text, markdown, or JSON formats.
