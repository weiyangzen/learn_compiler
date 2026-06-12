# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/fibonacci.hpp

## Purpose
This header provides header-only Fibonacci utilities for Boost.Math: exact iterative evaluation of the nth Fibonacci number in a caller-selected numeric type, an overflow-checked public wrapper, and a small stateful generator for consecutive values.

## Important APIs/Data Structures
- `boost::math::unchecked_fibonacci<T>(unsigned long long n)` computes without policy checks.
- `boost::math::fibonacci<T>(unsigned long long n, const Policy&)` adds an approximate overflow guard.
- `boost::math::fibonacci<T>(unsigned long long n)` uses the default policy.
- `boost::math::fibonacci_generator<T>` stores `n`, `a`, and `b`, exposes `operator()()` and `set(nth)`.
- `detail::fib_bits_phi` and `detail::fib_bits_deno` encode a bit-size estimate derived from Binet's formula.

## Control Flow
`unchecked_fibonacci` handles `n <= 2` directly, finds the highest set bit in `n`, then iterates through Dijkstra fast-doubling identities using `(a, b)` as adjacent Fibonacci values. The public `fibonacci` wrapper first checks whether the estimated number of bits exceeds `numeric_limits<T>::digits`; if so, it raises a policy overflow error, otherwise it delegates to the unchecked implementation. The generator returns the current `a`, advances `(a, b)` to the next pair, and can reseed itself with two unchecked evaluations.

## Dependencies
The file depends on Boost.Math constants only for namespace conventions, Boost.Math policy error handling, and standard `<cmath>`/`<limits>`. It is otherwise self-contained.

## Integration Points
The functions live directly in `boost::math` and integrate with Boost.Math policies for overflow behavior. The generator is noted as supporting reciprocal Fibonacci examples and can be used by iterative algorithms that need monotone Fibonacci values without repeated recomputation.

## Risks
`unchecked_fibonacci` can silently overflow fixed-width arithmetic. The public overflow check is conservative and only uses `numeric_limits<T>::digits`, so custom numeric types need meaningful limits. `fibonacci_generator::set(nth)` uses unchecked `nth + 1`, so extreme `unsigned long long` inputs can wrap.

## Test/Build Signals
Useful compile checks instantiate integer, floating, and multiprecision `T` values. Runtime tests should cover `n = 0, 1, 2`, fast-doubling boundaries around powers of two, overflow-policy behavior for small integer types, and generator sequences before and after `set`.
