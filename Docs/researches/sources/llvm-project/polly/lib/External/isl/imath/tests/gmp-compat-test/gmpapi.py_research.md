# Research: sources/llvm-project/polly/lib/External/isl/imath/tests/gmp-compat-test/gmpapi.py

## Purpose
`gmpapi.py` is the declarative catalog of GMP-compatible functions exercised by the compatibility test generator and runner. It records function names, return types, parameter types, output parameters, inout parameters, and custom-test requirements.

## Important APIs/Data Structures
`CType` is a small named type descriptor. `GMPAPI` stores a function signature plus metadata used by `genpytest.py` and `runtest.py`. The `apis` list covers integer `mpz_*` operations and rational `mpq_*` operations, including arithmetic, comparison, import/export, string conversion, canonicalization, and sign queries. `get_api(name)` performs linear lookup by API name.

## Control Flow
Importing the module constructs type singleton objects and the `apis` list. `GMPAPI.__init__()` derives `out_params`: non-void return values normally need no extra output comparison, while void or mixed-return APIs use declared output positions. `is_write_only()` distinguishes pure output arguments from inout arguments.

## Dependencies
The module only imports `sys`, though the shown code does not use it. Its consumers are the generator and runner in the same test directory.

## Integration Points
`genpytest.py` uses `apis` to emit wrapper functions and dispatch tables. `runtest.py` uses `get_api()` and the stored parameter types to convert text test cases into `ctypes` call arguments.

## Risks
The metadata is a single source of truth; incorrect output or inout annotations can produce false failures or missed mismatches. `get_api()` is linear but the list is small. The comment on `mpz_import` notes the signature is intentionally approximate because the test path is custom.

## Test/Build Signals
Healthy use is visible when generated wrappers include every listed non-custom API and `runtest.py` accepts test-case argument counts. Signature mismatches produce explicit runtime errors.
