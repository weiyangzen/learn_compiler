# Research: sources/rust/src/bootstrap/bootstrap.py

## Purpose
This Python script is the first-stage bootstrap launcher. It locates or creates configuration, downloads the stage0 toolchain, builds the Rust bootstrap binary with Cargo, and then executes that binary with the original user arguments.

## Important APIs/Data Structures
Important functions include `get`, `download`, `_download`, `verify`, `unpack`, `run`, `require`, `default_build_triple`, `parse_args`, `parse_stage0_file`, `bootstrap`, and `main`. Key classes are `Stage0Toolchain`, `DownloadInfo`, `FakeArgs`, and `RustBuild`. `RustBuild` owns config parsing, stage0 paths, toolchain download, Nix patching, Cargo command construction, vendoring checks, and bootstrap binary paths.

## Control Flow
`main()` handles help and timing, then calls `bootstrap(args)`. `bootstrap()` reads `bootstrap.toml`/`config.toml` or profile defaults, creates `RustBuild`, checks vendoring, downloads stage0 rustc/cargo/std components, builds `src/bootstrap/Cargo.toml`, and runs `build/bootstrap/debug/bootstrap`. Downloads are checksum-verified, extracted, and stamped; extraction may run in a multiprocessing pool.

## Dependencies
The script uses Python standard-library modules for argument parsing, subprocesses, hashing, tar extraction, temp files, multiprocessing, and platform detection. It shells out to `curl`, PowerShell on Windows fallback, `uname`, Cargo, rustc, and optionally Nix/patchelf.

## Integration Points
It is the implementation behind `x.py`/configured Makefile bootstrap entrypoints. It consumes `src/stage0`, profile defaults in `src/bootstrap/defaults`, bootstrap Cargo metadata, and environment variables such as `RUSTUP_DIST_SERVER`, `RUST_BOOTSTRAP_CONFIG`, `CARGOFLAGS`, `BOOTSTRAP_TRACING`, and vendoring-related settings.

## Risks
Network download and checksum handling are critical. Platform triple detection is broad and can fail on uncommon systems. The script uses a simple TOML line parser, so config syntax outside its expectations can be missed. Nix patching and Windows process cleanup are platform-sensitive.

## Test/Build Signals
Signals include `python -m unittest src/bootstrap/bootstrap_test.py`, successful stage0 download verification, successful `build_bootstrap_cmd` construction, and successful end-to-end `x.py` startup. Doctest-style examples in docstrings describe expected helper behavior.
