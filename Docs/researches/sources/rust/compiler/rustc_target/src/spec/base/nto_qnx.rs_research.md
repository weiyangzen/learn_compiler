# Research: sources/rust/compiler/rustc_target/src/spec/base/nto_qnx.rs

## Purpose
Defines common QNX Neutrino options, metadata, built-in QNX target constructors, and QNX-specific pre-link argument helpers.

## Important APIs/Data Structures
Important APIs are `opts`, `meta`, `aarch64`, `x86_64`, `pre_link_args`, `ApiVariant`, `Arch`, and private `get_iosock_param`. The target constructors define full `Target` values for AArch64 and x86_64 QNX.

## Control Flow
`opts` returns shared QNX options. `aarch64` and `x86_64` build full targets with data layouts and arch-specific options. `pre_link_args` selects a `qcc` variant and optionally adds an io-sock library search path derived from `QNX_TARGET`; `get_iosock_param` formats and leaks that dynamic argument.

## Dependencies
Uses linker flavor, link args, OS, RELRO, target metadata/options, target construction types, and environment variables.

## Integration Points
Concrete QNX target definitions can use the full constructors or helper pre-link args for API variants.

## Risks
`QNX_TARGET` environment dependency affects host builds. The i586 io-sock path is intentionally unsupported-looking. Leaking the constructed linker parameter is a pragmatic lifetime workaround.

## Test/Build Signals
QNX target construction tests, `qcc` link smoke tests, io-sock variant checks with/without `QNX_TARGET`, and data-layout validation are relevant.
