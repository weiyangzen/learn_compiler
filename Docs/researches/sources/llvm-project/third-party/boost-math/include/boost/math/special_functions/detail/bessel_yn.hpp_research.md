# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/detail/bessel_yn.hpp

## Purpose
This header implements integer-order Bessel functions of the second kind, `Y_n(x)`, for signed integer order and positive real argument. Since `Y_n` is the dominant recurrence solution, it primarily uses forward recurrence.

## Important APIs/Data Structures
The main API is `boost::math::detail::bessel_yn(int n, T x, const Policy& pol)`. It uses seed functions `bessel_y0` and `bessel_y1`, small-argument helper `bessel_yn_small_z`, and large-argument helper `asymptotic_bessel_y_large_x_2`. Recurrence state is stored in `prev`, `current`, `value`, and `factor`.

## Control Flow
The function rejects `x <= 0`, with a special overflow return for `x == 0 && n == 0`. Negative order is reflected using `Y_{-n} = (-1)^n Y_n`. For `x < epsilon`, it uses `bessel_yn_small_z` and scaling. If the large-`x` asymptotic limit holds, it uses the asymptotic helper. Orders `0` and `1` dispatch directly. Higher orders forward-recur from `Y_0` and `Y_1`, with an early scaling step when the first recurrence result is large.

## Dependencies
The header includes Boost config, `bessel_y0.hpp`, `bessel_y1.hpp`, small-argument series helpers, sign utilities, and policy error handling.

## Integration Points
This is the integer-order backend for public `cyl_neumann`. It interacts with zero-finding and derivative code indirectly through the top-level public Bessel functions.

## Risks
Forward recurrence can overflow for high order and small `x`; the file has limited scaling compared with more complex fractional-order machinery. Domain handling must preserve the distinction between real-domain errors and mathematical infinities.

## Test/Build Signals
Tests should cover zero and negative `x`, negative order, `n == 0/1`, `x < epsilon`, large-`x` asymptotic selection, and high-order recurrence overflow policy behavior.
