# Research: sources/rust/library/compiler-builtins/libm-test/examples/plot_domains.rs

## Purpose

This example generates text inputs from libm-test domain generators and launches a Julia plotting script to visualize domains.

## Important APIs/Data Structures

Constants and functions include `JL_PLOT`, `main`, `plot_one_operator`, and `plot_one_generator`. It uses `SpacedInput`, edge-case and spaced generators, `CheckCtx`, and selected operations `sqrtf`, `cosf`, and `cbrtf`.

## Control Flow

`main` creates `target/plots`, builds a Julia config string, plots three representative operators with spaced and edge-case generators, writes `config.toml`, and runs `julia examples/plot_file.jl`. Each generator writes exponential-format f32 inputs to a text file and appends config entries.

## Dependencies

Dependencies are libm-test generators, filesystem/process APIs, and an external Julia executable plus plotting script.

## Integration Points

It integrates as a developer visualization aid for generator/domain behavior rather than a CI test.

## Risks

The example can be very slow in release because it generates many datapoints. It assumes Julia is installed and the plotting script path is valid.

## Test/Build Signals

Signals are generated input files, a written config, and successful Julia script execution; build signal is `cargo run -p libm-test --example plot_domains`.
