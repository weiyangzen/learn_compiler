# Research: sources/sparse/validation/nocast.c

## Purpose
`sources/sparse/validation/nocast.c` is a Sparse validation fixture for nocast qualifier diagnostics. The harness names the scenario `nocast.c`. It feeds a focused C fragment to Sparse so parser, type checker, or linearization behavior can be compared with the embedded expectation.

## Important APIs/Data Structures
- Macros: `__nocast`.
- Types/data structures: `ulong_nc_t`.
- Functions or callable symbols: `use_val`, `use_ptr`, `good_use_address`, `good_deref`, `good_arith`, `good_ret_samecast`, `bad_ret_biggercast`, `bad_ret_signcast`, `bad_ret_smallercast`, `assign_val`, `assign_via_ptr`, `assign_ptr`, `implicit_assign_to`, `bad_implicit_arg_to`, `good_implicit_ret_ul`, `bad_implicit_ret_us`, plus 6 more.
- Objects/globals touched by the test: `bad_ptr_from`, `good_ul`, `bad_ull`, `bad_l`, `bad_i`, `bad_mod`, `ul`, `us`, `ull`, `l`, `good_assign_sametype`.
- Attributes under test: `nocast`.

## Control Flow
The exercised flow includes explicit returns (14). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness can use the default Sparse invocation or include this file from another validation case. The reportable integration point is the front-end parser/type-checker diagnostics and, where requested, emitted linear IR.

## Risks
- Diagnostic wording and source locations are part of the contract; parser or type-checker changes can break this test even when the core behavior is still correct.
- Macro expansion, include level, and predefined macro state are easy to perturb through seemingly unrelated preprocessor updates.
- GNU attribute grammar and attribute propagation must stay consistent across declarations, function pointers, and redeclarations.

## Test/Build Signals
- `check-name`: nocast.c
- Expected diagnostics block has 39 non-empty line(s); representative text: `nocast.c:34:33: warning: incorrect type in initializer (different base types)`.
