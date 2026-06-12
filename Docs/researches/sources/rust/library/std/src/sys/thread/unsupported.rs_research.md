# Research: sources/rust/library/std/src/sys/thread/unsupported.rs

## Purpose
`thread/unsupported.rs` supplies stubs for targets without thread support or for functions unavailable on a specific target. It preserves the internal API while failing or no-oping in predictable ways.

## Important APIs/Data Structures
- `Thread(!)` is uninhabited.
- `DEFAULT_MIN_STACK_SIZE` is `64 * 1024`.
- `Thread::new` returns an unsupported error after type-checking the `ThreadInit` path.
- `join` is unreachable due to the uninhabited handle.
- `available_parallelism`, `current_os_id`, `yield_now`, `set_name`, and `sleep` are fallback functions.

## Control Flow
Spawn always fails with `io::ErrorKind::Unsupported`. The dummy init call is never executed but keeps type signatures checked. Yield and set-name are no-ops; current OS ID returns `None`; sleep panics or otherwise reports unsupported depending on the implementation path.

## Dependencies
- `ThreadInit`, `CStr`, `Duration`, `NonZero`, and `io`.

## Integration Points
- Used as the default backend in `thread/mod.rs` and as partial fallback for targets lacking individual capabilities.
- Public thread spawning maps this unsupported result to user-visible errors.

## Risks
- Accidentally selecting this backend for a threaded target disables thread creation.
- No-op naming/yielding can hide missing platform support if cfg routing is wrong.

## Test/Build Signals
- Unsupported targets should assert spawn returns `Unsupported`.
- Cross-target builds should confirm only intentionally unsupported functions are imported from this module.
