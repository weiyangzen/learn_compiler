# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/bernoulli.hpp

## Purpose
This header exposes Bernoulli number and tangent number APIs: `bernoulli_b2n` for even Bernoulli numbers and `tangent_t2n` for tangent numbers. It selects between unchecked table data, overflow handling, and the Bernoulli cache implementation in the detail header.

## Important APIs/Data Structures
- Public scalar APIs: `bernoulli_b2n<T>(int i, Policy)`, `bernoulli_b2n<T>(int i)`, `tangent_t2n<T>(int i, Policy)`, and `tangent_t2n<T>(int i)`.
- Public range APIs write `number_of_bernoullis_b2n` or `number_of_tangent_t2n` values to an `OutputIterator`.
- Detail dispatch: `bernoulli_number_imp` is specialized by `std::integral_constant<int, bernoulli_imp_variant<T>::value>`.
- Uses `unchecked_bernoulli_imp`, `max_bernoulli_b2n`, and `get_bernoulli_numbers_cache`.

## Control Flow
Scalar APIs validate non-negative indices, then call the output-iterator implementation for one value. For types with static table support, indices up to `max_bernoulli_b2n<T>::value` are read from `unchecked_bernoulli_imp`; beyond that, non-cache variants raise signed overflow. The `tag == 0` path short-circuits table-only requests and delegates remaining work to the cache. Tangent numbers always flow through the cache.

## Dependencies
Direct dependencies are `math_fwd.hpp`, `detail/unchecked_bernoulli.hpp`, and `detail/bernoulli_details.hpp`. This file depends on policies and cache types made available through those includes.

## Integration Points
This is the public facade for `detail/bernoulli_details.hpp`. It converts user-facing index and iterator calls into the cache-copy APIs, while relying on detail metadata to choose table versus computed implementations.

## Risks
Negative index handling writes through the iterator before raising in range overloads, which matters for unusual policy configurations. Overflow signs alternate by index in the table-overflow path. Thread-safety and cache growth are delegated to the detail cache; incorrect `bernoulli_imp_variant` selection would change both performance and overflow behavior.

## Test/Build Signals
Test signals include first known Bernoulli values, values exactly at and just past `max_bernoulli_b2n`, negative-index policy handling, tangent number generation, range output length, and builds with threaded and unthreaded cache configurations.
