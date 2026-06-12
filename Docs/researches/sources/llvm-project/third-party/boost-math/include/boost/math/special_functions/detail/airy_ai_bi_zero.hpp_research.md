# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/detail/airy_ai_bi_zero.hpp

## Purpose
This detail header provides initial guesses and Newton function objects for zeros of Airy Ai and Bi on the negative real axis. It supports the public zero APIs in `airy.hpp`.

## Important APIs/Data Structures
- Forward declarations: `airy_ai_imp`, `airy_bi_imp`, `airy_ai_prime_imp`, and `airy_bi_prime_imp`.
- Shared asymptotic helper: `airy_zero::equation_as_10_4_105`.
- Initial guess functions: `airy_ai_zero_detail::initial_guess` and `airy_bi_zero_detail::initial_guess`.
- Newton function objects: `function_object_ai_and_ai_prime` and `function_object_bi_and_bi_prime`, each returning `boost::math::tuple<T, T>`.

## Control Flow
For ranks 0 through 10, each initial-guess function returns hard-coded tabulated values. For larger ranks it computes an asymptotic parameter involving pi and rank, evaluates the equation 10.4.105 correction using `cbrt`, and negates the result to target the negative-axis zero. Function objects store a policy reference and return paired function/derivative values for Newton iteration.

## Dependencies
Direct dependencies include Boost config, tuple tools, constants, and `cbrt.hpp`. The header relies on `airy.hpp` to provide the forward-declared Airy implementation functions.

## Integration Points
`airy.hpp` includes this detail header, then uses its guesses and function objects in `airy_ai_zero_imp` and `airy_bi_zero_imp`. The dependency is intentionally cyclic at the declaration level: this file knows the signatures, and the including header later defines them.

## Risks
Incorrect tabulated guesses or asymptotic coefficients directly affect Newton convergence. Rank zero is represented as guess zero, but public APIs decide whether rank zero is valid. Function objects hold policy references, so they require the policy object passed from the caller to outlive the Newton invocation. CUDA pragmas suppress copy-constructor warnings and should remain scoped.

## Test/Build Signals
Tests should verify first ten guesses lead to known zeros after Newton refinement, large-rank asymptotic convergence, Ai/Bi distinction, policy propagation through function objects, and GPU/CUDA compilation of function-object copies.
