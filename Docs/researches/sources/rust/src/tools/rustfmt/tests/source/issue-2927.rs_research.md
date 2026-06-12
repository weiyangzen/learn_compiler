# Research: sources/rust/src/tools/rustfmt/tests/source/issue-2927.rs

## Purpose
This file is a regression fixture for rustfmt issue 2927; import/use-tree ordering fixture; edition- or style-edition-sensitive formatting fixture. It exists as formatter input, so its primary purpose is to preserve a specific source shape for rustfmt regression comparison, not to provide a production library module.

## Important APIs/Data Structures
no reusable production API; the file is primarily top-level fixture syntax.
Notable fixture features: feature gates `uniform_paths`; inline rustfmt directives such as `// rustfmt-edition: 2018`; 1 attributes.

## Control Flow
The fixture is parsed as a small Rust module, then rustfmt walks top-level item parsing and whitespace normalization while preserving source semantics and selected trivia.

## Dependencies
use imports `futures::prelude::*`, `http_03::cli::Cli`, `hyper::{service::service_fn_ok, Body, Response, Server}`, `::log::{error, info, log}`, `structopt::StructOpt`.

## Integration Points
Integrated through rustfmt regression tests that load files under `tests/source` and compare formatted output with the corresponding expected target fixture. Inline `// rustfmt-*` comments are consumed by the rustfmt test harness/config parser.

## Risks
inline rustfmt configuration changes the expected formatter behavior; comment attachment and wrapping can shift item boundaries.

## Test/Build Signals
7 total line(s), 7 nonblank line(s); source ends with newline; 1 inline rustfmt directive(s). Build signal is formatter-regression oriented: run the rustfmt test suite or the specific formatter comparison harness rather than expecting this fixture to compile as an isolated crate.
