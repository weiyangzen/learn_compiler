# Research: sources/llvm-project/polly/lib/External/isl/isl_insert_domain_templ.c

## Purpose
`isl_insert_domain_templ.c` is a small generic template that adds a domain to a function-like isl object that is currently defined over a parameter domain. The including file supplies `TYPE` and `FN` macros so the same logic can be emitted for multiple object families.

## Important APIs/Data Structures
- Generated function: `FN(TYPE,insert_domain)(__isl_take TYPE *obj, __isl_take isl_space *domain)`.
- Requires generated or existing methods for `TYPE`: `peek_space`, `from_range`, `add_dims`, `reset_domain_space`, and `free`.
- Uses `isl_space` checks and transformations: `isl_space_check_is_proper_set`, `isl_space_check_is_set`, `isl_space_dim`, and `isl_space_replace_params`.

## Control Flow
- Fetch the current object space without taking ownership through `FN(TYPE,peek_space)`.
- Validate that `domain` is a proper set and that the object currently has set-like parameter-domain space.
- Determine the number of set dimensions in the new domain.
- Replace the parameters of `domain` with the object's space, convert the object to a range function, add input dimensions, and reset the domain space to the supplied domain.
- On any failure, free both the input domain and the consumed object.

## Dependencies
- Depends on macro definitions from the including context and on `isl_space` domain/range transformation APIs.
- It assumes the target `TYPE` follows isl ownership annotations and supports map-like domain/range operations.

## Integration Points
- Used by generated implementations for affine or multi-affine style objects that need to move from parameter-only functions to functions over a concrete domain.
- Bridges parameter-domain parsing/building code with normal domain-aware object operations.

## Risks
- Because this is a template, incorrect macro setup in an includer can produce type-correct-looking but semantically wrong generated APIs.
- The function assumes `domain` is a proper set and `obj_space` is a set; callers that pass maps or malformed spaces are rejected.
- Ownership is destructive: failed validation frees `obj`, which is standard isl style but important for callers.

## Test/Build Signals
- Build coverage depends on every includer instantiating the template with a valid `TYPE` operation set.
- Tests should verify inserted-domain objects have the expected input dimension count, preserved parameters, reset domain space, and proper cleanup/error behavior for invalid spaces.
