# Research: sources/llvm-project/openmp/runtime/src/thirdparty/ittnotify/ittnotify_static.h

## Purpose

This header is the central ITT Notify API inventory for the static dispatcher. It does not define ordinary functions by itself; instead, it lists every API through `ITT_STUB` and `ITT_STUBV` macro invocations so includers can generate declarations, function-pointer definitions, init stubs, and dispatch-table entries from one source of truth.

## Important APIs and Data Structures

- `ITT_STUB(api, type, name, args, params, func_name_in_dll, group, printf_fmt)` describes APIs that return a value.
- `ITT_STUBV(api, type, name, args, params, func_name_in_dll, group, printf_fmt)` describes void APIs.
- `__ITT_INTERNAL_INIT` selects the subset with local static implementations, including domain creation, module load/unload with sections, string handle creation, counter creation, pause/resume, thread naming/ignore, histogram creation, and `enable_attach`.
- Without `__ITT_INTERNAL_INIT`, the header lists the broader external API surface: synchronization, suppression, model, heap, task, frame, counter, marker, event, state, stack stitch, clock-domain, metadata, relation, track, arrays, module, and histogram submission APIs.
- `__ITT_INTERNAL_BODY` suppresses some constructor-style entries when a consumer only wants non-body declarations.

## Control Flow

The header's behavior is entirely controlled by preprocessor inclusion context. `ittnotify_static.cpp` first includes it with macros that create local init stubs for `__ITT_INTERNAL_INIT` entries, then includes it again to declare pointer variables for all entries, and later includes it two more times to build `api_list` entries with different fallback behavior. Other headers can use the same list to declare public pointer types.

Each macro entry carries four integration facts: the C calling convention macro (`ITTAPI` or `LIBITTAPI`), the public API spelling, the actual collector symbol name, and the group mask used by `_N_(init_ittlib)` to decide whether the pointer should be resolved or nullified. The `params` and `printf_fmt` fields let macro consumers build forwarding calls or diagnostics without duplicating argument lists.

## Dependencies

The header depends on `ittnotify_config.h` for platform constants, calling-convention macros, and ITT type declarations. It expects `ITT_STUB`, `ITT_STUBV`, `ITT_FORMAT`, and `ITT_NO_PARAMS` to be defined or defaultable by the includer. Platform gates choose `A`/`W` Windows APIs versus single narrow-string POSIX APIs.

## Integration Points

This file binds the public ITT surface to the dispatcher in `ittnotify_static.cpp`. The group masks come from `ittnotify_types.h` and drive environment-controlled activation. Legacy names listed here must stay consistent with `legacy/ittnotify.h`, because legacy macros expand to function-pointer variables generated from this list. New API additions need corresponding type declarations in the public headers and a correct group classification here.

## Risks

Because this is macro-generated API metadata, argument-list drift is the main risk: a mismatch between public declarations, `params`, and collector symbol signatures can compile in one inclusion mode but fail or mis-dispatch in another. Platform branches can also hide missing Windows wide-string or POSIX narrow-string variants. Group masks affect runtime availability; assigning an API to the wrong group can silently nullify it when a tool expects it. The `printf_fmt` strings are metadata and are not type-checked against arguments.

## Test and Build Signals

The best build signal is compiling every consumer inclusion mode: internal init stubs, pointer definitions, and API-list generation. Platform builds should cover Windows and non-Windows branches. Runtime smoke tests should confirm representative APIs from each group are nullified when their group is disabled and resolved when a test collector exports the expected `__itt_*` symbol.
