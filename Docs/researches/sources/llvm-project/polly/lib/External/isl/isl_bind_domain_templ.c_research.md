# Research: sources/llvm-project/polly/lib/External/isl/isl_bind_domain_templ.c

## Purpose

`isl_bind_domain_templ.c` is a template that adds domain-binding operations to isl object types. It turns domain dimensions, or wrapped-domain dimensions, into parameters identified by an `isl_multi_id`, while resolving any existing parameters with the same identifiers.

## Important APIs/Data Structures

- Template macros `TYPE` and `FN(TYPE,...)` generate type-specific functions.
- `FN(TYPE,bind_domain)()` binds ordinary domain dimensions to named parameters.
- `FN(TYPE,bind_domain_wrapped_domain)()` binds the domain of a wrapped relation in an object whose domain has relation form.
- `FN(TYPE,merge_param)()` equates an existing parameter with an input dimension, drops the input dimension, moves the parameter into the input position, and resets the domain space.
- `isl_multi_id`, `isl_space`, `isl_aff`, and `isl_multi_aff` provide the identifier tuple and dimension-transform machinery.

## Control Flow

Binding first validates that the supplied identifier tuple has the expected domain or wrapped-domain tuple space. It then scans the initial domain identifiers and, for each one already present as a parameter, calls `merge_param()` to plug the parameter value into the matching input dimension and remove the redundant parameter. Finally it uses the corresponding `isl_space_bind_*` operation and resets the object space.

## Dependencies

The template depends on `isl/space.h` and on the including translation unit providing methods such as `get_space`, `get_domain_space`, `find_dim_by_id`, `pullback_multi_aff`, `drop_dims`, `move_dims`, `reset_space`, `reset_domain_space`, and `free` for `TYPE`.

## Integration Points

Generated bind functions integrate with isl object APIs that support domain spaces and pullbacks, such as maps, multi-affine objects, or polynomial-like types depending on the includer. They preserve identifier semantics when domain names are promoted to parameters.

## Risks

The code deliberately performs dimension moves that destroy or rewrite spaces, so it separately repairs the object space after transformations. Incorrect tuple validation or identifier ordering can silently bind the wrong dimension. The template relies on every includer providing compatible `TYPE` operations and ownership conventions.

## Test/Build Signals

Build signals are successful instantiation for all includers. Runtime signals include binding domains with no colliding parameters, binding when parameters with the same ids already exist, rejecting mismatched tuple spaces, and preserving expected spaces after wrapped-domain binding.
