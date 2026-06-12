# Research: sources/pkgconf/fuzzer/meson.build

## Purpose
`fuzzer/meson.build` defines the Meson target for the parser fuzzing harness. It builds a libFuzzer executable and provides run targets to prepare and execute a parser fuzzing corpus.

## Important APIs and Data Structures
The file defines `parser_fuzzer_exe` as an executable from `parser-fuzzer.c`, linked against `dep_libpkgconf`, with include directory `..`, and with `-fsanitize=fuzzer` in both compile and link args. It computes `fuzz_root`, `corpus_dir`, and `seed_dir`, then declares `fuzz-prepare` and `fuzz-parser` run targets.

## Control Flow
During Meson configuration, the executable and run targets are registered. Running `fuzz-prepare` creates the build-local corpus directory. Running `fuzz-parser` invokes the fuzzer executable with corpus and seed directories as arguments.

## Dependencies
This file depends on Meson variables defined by the parent build, especially `dep_libpkgconf`. It assumes a compiler/linker that supports libFuzzer via `-fsanitize=fuzzer` and a seed corpus under `tests/lib1`.

## Integration Points
The fuzzer target exercises `parser-fuzzer.c`, which calls libpkgconf package parsing APIs. It is not installed and is intended for developer/CI fuzzing workflows.

## Risks
`-fsanitize=fuzzer` is compiler-specific, so non-Clang or unsupported toolchains may fail to configure or build. The `mkdir` run target assumes a shell environment with `mkdir`. The fuzzer run target does not itself depend on `fuzz-prepare`, so users may need to run preparation first.

## Test and Build Signals
Run Meson setup with a libFuzzer-capable compiler, build `parser-fuzzer`, run `meson compile fuzz-prepare`, and then `meson compile fuzz-parser` or the equivalent backend target. A quick smoke run should parse seed files without crashing.
