# Research: sources/rust/library/stdarch/examples/gaussian.rs

## Purpose

This file demonstrates a 3x3 Gaussian blur over unsigned 8-bit images. On Hexagon targets it uses HVX intrinsics for vectorized separable filtering; on other targets it runs a pure Rust reference implementation.

## Important APIs/Data Structures

- `WIDTH` and `HEIGHT` define a deterministic 256x16 test image.
- The Hexagon-only `hvx` module selects `core_arch::arch::hexagon::v64` or `v128` based on `hvx-length128b`.
- `VLEN` is 64 or 128 bytes depending on HVX vector length.
- `vertical_121_pass` applies the vertical `[1 2 1]` pass using `HvxVectorPair` widening arithmetic.
- `horizontal_121_pass` applies the horizontal `[1 2 1]` pass using HVX vector alignment operations for neighboring bytes.
- `hvx::gaussian3x3u8` applies the two-pass filter across interior rows.
- `gaussian3x3u8_reference` computes the full 3x3 kernel in scalar Rust.
- `generate_test_pattern` creates deterministic input data.
- Hexagon `main` uses a local `AlignedBuf` wrapper to provide 128-byte alignment.

## Control Flow

On Hexagon, `main` allocates aligned source, HVX output, temporary, and reference buffers. It fills the source pattern, runs `hvx::gaussian3x3u8`, runs the scalar reference, then compares interior pixels with a tolerance of one least significant bit using Hexagon scalar intrinsics for absolute difference and max.

On non-Hexagon targets, `main` creates vector buffers, fills the source pattern, runs only `gaussian3x3u8_reference`, counts changed interior pixels, and prints a reference-pass message.

Within the HVX implementation, each interior row is processed by first applying a vertical pass into `tmp`, then a horizontal pass into the destination row. The pass functions load HVX vectors, widen byte arithmetic to halfword pairs, add rounding constants, shift, saturate back to bytes, and store results.

## Dependencies

- Hexagon builds depend on `core_arch::arch::hexagon::{v64,v128}` and scalar Hexagon intrinsics.
- Nightly Hexagon features `stdarch_hexagon` and `hexagon_target_feature` are enabled only on `target_arch = "hexagon"`.
- Non-Hexagon builds depend only on standard library allocation and printing.
- The documented Hexagon build path depends on a Hexagon target, linker, sysroot, QEMU runner, and `-Zbuild-std`.

## Integration Points

- Registered as the `gaussian` binary in `examples/Cargo.toml`.
- Serves as an executable example for HVX vector pair arithmetic and target-feature-gated intrinsics.
- Reference implementation provides a correctness oracle for the target-specific path.
- The dimensions are chosen so `WIDTH` is a multiple of both 64-byte and 128-byte HVX vector lengths.

## Risks

- HVX functions are unsafe and rely on pointer validity, stride correctness, width being a multiple of `VLEN`, and buffer alignment.
- Horizontal boundary handling in the HVX path uses zero vectors at chunk boundaries, while the scalar reference only writes interior columns; comparisons skip first and last columns but still depend on row-interior behavior.
- The HVX path writes only interior rows and leaves borders at initialized values.
- The tolerance of one LSB can hide small rounding differences but may also hide certain arithmetic-order bugs.
- Non-Hexagon runs do not exercise the intrinsic implementation.

## Test/Build Signals

- Non-Hexagon run command: `cargo +nightly run -p stdarch_examples --bin gaussian`.
- Hexagon build/run commands are documented in the file header with `RUSTFLAGS`, `--target hexagon-unknown-linux-musl`, `-Zbuild-std`, and `qemu-hexagon`.
- Hexagon success prints `Gaussian 3x3 HVX test passed!` with max difference.
- Non-Hexagon success prints `Gaussian 3x3 reference test passed!` and a changed-pixel count.
