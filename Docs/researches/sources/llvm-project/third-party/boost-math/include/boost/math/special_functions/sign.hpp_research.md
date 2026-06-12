# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/sign.hpp

## Purpose
`sign.hpp` implements Boost.Math sign-related utilities: sign-bit inspection, arithmetic sign classification, sign toggling, and sign copying. It includes bit-level paths for IEEE-like floating types and simpler generic paths for other types.

## Important APIs/Data Structures
- `boost::math::signbit(x)` returns `1` when the sign bit is set, otherwise `0`.
- `boost::math::sign(z)` returns `-1`, `0`, or `1`.
- `boost::math::changesign(x)` toggles the sign bit or returns `-x` on generic paths.
- `boost::math::copysign(x, y)` returns `x` with `y`'s sign.
- `detail::fp_traits<T>` supplies method tags such as `native_tag`, `generic_tag`, `ieee_copy_all_bits_tag`, and `ieee_copy_leading_bits_tag`.

## Control Flow
Public functions promote inputs with `promote_args_permissive`, select an `fp_traits` method tag, and dispatch to `detail::*_impl`. Native signbit uses `std::signbit` when configured. Generic signbit compares `x < 0`, while IEEE paths read the encoded sign bit. `changesign` either negates generically or flips the sign bit through the type's bit traits. `copysign` compares sign bits and changes the first value only when needed.

## Dependencies
The header depends on Boost.Math config, `math_fwd.hpp`, and `special_functions/detail/fp_traits.hpp`. NVRTC builds use reduced aliases to CUDA device `::signbit`, `::copysign`, and `::copysignf`.

## Integration Points
These helpers are common building blocks for Boost.Math special functions that need signed-zero or NaN sign preservation. The bit-trait integration is the key compatibility layer for built-in and extended floating types.

## Risks
Generic paths do not preserve signed-zero or NaN sign semantics. Special long-double handling for GCC double-double layouts uses implementation-specific representation assumptions. NVRTC aliases do not expose the full host-side trait machinery. `copysign` promotes both arguments, which can change precision/type behavior for mixed arguments.

## Test/Build Signals
Tests should cover positive/negative finite values, `+0` and `-0`, signed NaNs if supported, infinities, mixed-type `copysign`, and long-double layouts. GPU/NVRTC compilation should be checked separately because it uses different implementations.
