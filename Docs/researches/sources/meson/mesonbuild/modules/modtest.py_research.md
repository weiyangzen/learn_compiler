# Research: sources/meson/mesonbuild/modules/modtest.py

## Purpose
This module is a minimal Meson extension module used for module loading or extension-module tests. It exposes a single method that prints a message.

## Important APIs/Data Structures
`TestModule` extends `NewExtensionModule` and registers `print_hello`. `INFO = ModuleInfo('modtest')` identifies the module. `print_hello()` accepts no positional arguments and no kwargs.

## Control Flow
Initialization registers the `print_hello` method. Calling it prints `Hello from a Meson module` to stdout and returns `None`. `initialize()` constructs and returns `TestModule`.

## Dependencies
The module depends only on Meson's extension module base classes and `noPosargs`/`noKwargs` decorators. Type-only imports reference `ModuleState`, `Interpreter`, and base object types.

## Integration Points
The module integrates with Meson's module import system through `initialize()`. It is useful as a smoke test for method dispatch and output, not as production build functionality.

## Risks
The method writes directly to stdout rather than Meson's logging system, so behavior may differ from normal modules. Because it has no build graph output, it should not be used for real build logic.

## Test/Build Signals
Signals are successful module import, rejection of args/kwargs, and the exact printed message. No build targets or install outputs are expected.
