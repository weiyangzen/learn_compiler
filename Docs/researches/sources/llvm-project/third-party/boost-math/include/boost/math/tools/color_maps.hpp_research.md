# Research: sources/llvm-project/third-party/boost-math/include/boost/math/tools/color_maps.hpp

## Purpose
This header provides Boost.Math color-map utilities for converting normalized scalar values into RGB triples and RGBA bytes. It embeds seven 256-entry floating-point lookup tables: `extended_kindlmann`, `kindlmann`, `inferno`, `black_body`, `plasma`, `smooth_cool_warm`, and `viridis`. When a local `lodepng.h` is available, it also exposes `write_png` for writing RGBA image buffers.

## Important APIs/Data Structures
The public APIs are `viridis`, `smooth_cool_warm`, `plasma`, `black_body`, `inferno`, `kindlmann`, `extended_kindlmann`, and `to_8bit_rgba`. Each map returns `std::array<Real, 3>` and defaults `Real` to `float`. `detail::color_map_` is the shared interpolation engine over `std::array<std::array<Real, 3>, 256>`. `to_8bit_rgba` converts a real RGB triple to `std::array<std::uint8_t, 4>` with alpha set to 255.

## Control Flow
Each public color-map function forwards the input scalar and the selected table to `detail::color_map_`. The helper requires a floating-point `Real`, maps NaN to zero, clamps finite values to `[0, 1]`, returns the last table row for exact one, otherwise multiplies by 255, floors to an index, and linearly interpolates adjacent rows. Byte conversion square-roots each channel for gamma correction, clamps it, scales by 255, and appends opaque alpha.

## Dependencies
The header depends on `<algorithm>`, `<array>`, `<cmath>`, `<cstdint>`, and Boost.Math `fpclassify` for `isnan`. Optional PNG support depends on `lodepng.h`, `<iostream>`, `<string>`, and `<vector>`.

## Integration Points
The utilities can feed visualization code, error plots, and other Boost.Math tooling that needs perceptually useful palettes. Optional `write_png` expects a row-major RGBA byte buffer with the top row first, matching lodepng conventions.

## Risks
The embedded tables make this header large and compile-time heavy. `__has_include("lodepng.h")` changes the public API depending on include paths. The public map functions are not marked `inline`, so inclusion in multiple translation units can be risky for non-template functions only; the template APIs themselves are safe. `to_8bit_rgba` relies on implicit floating-to-integer conversion after scaling.

## Test/Build Signals
Useful signals are compile tests for each map with `float`, `double`, and invalid non-floating types; runtime checks for NaN, underflow, overflow, exact zero, and exact one; byte output checks for clamping and alpha; and an optional lodepng-enabled build that verifies `write_png` link and encode behavior.
