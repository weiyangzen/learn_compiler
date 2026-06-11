# Research: sources/perfetto/python/tools/code_format_rust.py

Source group: `group-007481-30638ebdba30`
Grouped report: `Docs/researches/groups/group-007481-30638ebdba30_research.md`

## `sources/perfetto/python/tools/code_format_rust.py`
Purpose: Rust formatter wrapper using `rustfmt`.

Important symbols/configuration: uses `ROOT_DIR/buildtools/rustup` and `.cargo` as explicit `RUSTUP_HOME`/`CARGO_HOME`, targets `.rs`, and passes `--edition 2024 --unstable-features --skip-children`.

Dependencies/integration: assumes local `.cargo/bin/rustfmt` exists and integrates with the common formatter runner.

Risks/study notes: formatter invocation depends on repo-managed toolchains; missing install yields a clear presubmit-style exit.
