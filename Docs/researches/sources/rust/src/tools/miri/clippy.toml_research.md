# Research: sources/rust/src/tools/miri/clippy.toml

## Purpose
This Clippy configuration permits arithmetic side-effect lints for specific rustc numeric wrapper types used by Miri.

## Important APIs/Data Structures
The only setting is `arithmetic-side-effects-allowed`, listing `rustc_abi::Size` and `rustc_apfloat::ieee::IeeeFloat`.

## Control Flow
There is no runtime flow. Clippy reads the TOML setting during lint analysis and suppresses arithmetic-side-effect warnings for the listed types.

## Dependencies
It depends on Clippy recognizing this configuration key and on the rustc-private type paths remaining valid.

## Integration Points
The config is used by `./miri clippy`, editor rust-analyzer override commands, and CI warning-deny builds.

## Risks
If type paths change, the allowance may stop applying. Over-broad allowances could hide bugs, but this file is narrow.

## Test/Build Signals
`./miri clippy` under `-D warnings` is the direct signal that the lint configuration remains accepted and sufficient.
