# Research: sources/rust/src/tools/rust-analyzer/crates/stdx/src/thread/intent.rs

## Purpose
This file maps rust-analyzer thread intents to platform quality-of-service behavior. It provides an opaque facade over Apple QoS APIs with no-op fallback elsewhere.

## Important APIs and Data Structures
`ThreadIntent` has ordered variants `Worker` and `LatencySensitive`. Private methods apply and assert the current thread QoS. Apple builds define `QoSClass` values from background through user-interactive; non-Apple builds use a dummy `Default`.

## Control Flow
Thread creation calls `apply_to_current_thread`, which maps intent to QoS and invokes platform code. Debug pool jobs call `assert_is_used_on_current_thread`. On Apple, `pthread_set_qos_class_self_np` and `pthread_get_qos_class_np` implement the behavior; other platforms do nothing.

## Dependencies
It depends on `libc` on Apple targets and standard cfg selection elsewhere.

## Integration Points
`thread.rs` applies intents to newly spawned threads, and `thread/pool.rs` switches worker QoS per job. The enum order documents priority from low to high.

## Risks
Apple API failures panic to preserve the invariant that rust-analyzer does not mix QoS with incompatible manual scheduling. Windows QoS is not implemented. Non-Apple assertions are disabled because QoS is unavailable.

## Test/Build Signals
Apple runtime tests can verify QoS class changes and assertion behavior. Cross-platform build checks ensure non-Apple fallback compiles.
