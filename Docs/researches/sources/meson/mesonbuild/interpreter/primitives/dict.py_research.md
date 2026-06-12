# Research: sources/meson/mesonbuild/interpreter/primitives/dict.py

## Purpose
`dict.py` implements Meson DSL dictionary behavior by wrapping Python dictionaries in `DictHolder`. It provides dictionary methods, merge and membership operators, deterministic key/value access, and tuple iteration for `foreach`.

## Important APIs/Data Structures
- `DictHolder(ObjectHolder[dict], IterableObject)` is the interpreter wrapper for dictionaries.
- `TRIVIAL_OPERATORS` implements dictionary merge with `+`, equality, inequality, `in`, and `not in`.
- `has_key_method()`, `keys_method()`, `values_method()`, and `get_method()` implement public methods.
- `op_index()` implements `dict['key']`.
- `_keys_getter()` returns sorted keys, which drives deterministic `keys()` and `values()` output.

## Control Flow
Dictionary literals are evaluated by `InterpreterBase.evaluate_dictstatement()`, which resolves keys and holderifies the raw dict. Method decorators validate key and fallback types. `get()` returns the stored value, optional fallback, or raises when the key is missing. Iteration returns `(key, value)` tuples and reports tuple size `2` to `foreach`.

## Dependencies
- `interpreterbase` holder, iterable, operator, method, feature, decorator, and exception helpers.

## Integration Points
- `foreach key, value : dict` depends on `iter_tuple_size()` and `iter_self()`.
- `kwargs` expansion in `InterpreterBase.expand_default_kwargs()` requires dictionary values.
- Many keyword validators and option overrides use dictionaries as raw DSL values.

## Risks
- `+` merges dictionaries with right-hand values overriding left-hand values.
- `keys()` and `values()` sort by key, which may differ from insertion order expectations.
- `values()` is feature-gated as a newer method.
- Missing-key diagnostics differ between `get()` without fallback and indexing.

## Test/Build Signals
- DSL tests should cover dict literals, duplicate keys, key membership, merge precedence, sorted `keys()`/`values()`, `get()` fallback, indexing errors, and tuple `foreach`.
