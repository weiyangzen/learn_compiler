# Research: sources/meson/mesonbuild/interpreterbase/baseobjects.py

## Purpose
`baseobjects.py` defines the object model for Meson's interpreter runtime. It provides base classes for callable/interpretable objects, primitive holders, iterable objects, mutable markers, context managers, and static-introspection sentinel objects.

## Important APIs/Data Structures
- Type aliases such as `TYPE_var`, `TYPE_kwargs`, and `TYPE_elementary` describe values accepted by the DSL.
- `InterpreterObject` registers Meson methods and operators through subclass initialization.
- `MesonInterpreterObject` is the base for non-primitive interpreter objects.
- `ObjectHolder` wraps holdable primitive or Meson objects and hides the wrapper from user-facing display.
- `IterableObject` defines the `foreach` iteration contract.
- `MutableInterpreterObject` marks objects that must be copied on assignment.
- `UnknownValue` and `UndefinedVariable` are static-introspection sentinels.
- `ContextManagerObject` supports `testcase` context management.

## Control Flow
When subclasses are created, `InterpreterObject.__init_subclass__()` rebuilds their method and operator maps from the MRO and decorator metadata. Runtime method calls flatten arguments and resolve second-level holders unless a method opts out. Operator calls first handle trivial typed operators, then explicit operator methods, and finally raise unsupported-operator diagnostics.

`ObjectHolder` overrides equality and inequality to compare the held raw object exactly by type, preserving Meson DSL type strictness.

## Dependencies
- Parser nodes for current-node tracking and type aliases.
- `helpers.flatten()` and `resolve_second_level_holders()` for argument normalization.
- `MesonOperator` for operator dispatch.
- Meson base types and exceptions from `mesonlib` and `exceptions`.

## Integration Points
- All primitive holder files subclass `ObjectHolder`.
- `InterpreterBase` stores variables and builtins as `InterpreterObject` instances and relies on holder maps.
- Decorators annotate methods and operators that are collected here.
- `foreach`, `testcase`, and mutable assignment behavior depend on the marker/base classes in this file.

## Risks
- Method/operator registration depends on class creation order and decorator attributes; mistakes silently change the public DSL surface.
- Exact-type equality can surprise when Python subclassing is involved, but is required for Meson compatibility.
- Flattening defaults affect method semantics; methods handling nested arrays must opt out.
- Returning non-holder raw values from interpreter methods violates `InterpreterBase` holderification rules.

## Test/Build Signals
- Unit tests should cover method registration inheritance, operator dispatch, invalid operator errors, exact-type comparisons, argument flattening opt-outs, and iterable contracts.
- Full interpreter tests indirectly validate holder behavior for all primitives and Meson objects.
