# Research: sources/rust/library/panic_abort/src/zkvm.rs

## Purpose

`zkvm.rs` forwards Rust panic messages to the zkVM panic syscall before aborting, allowing RISC Zero zkVM environments to receive meaningful panic text.

## Important APIs and Data Structures

- `zkvm_set_abort_message` accepts `&mut dyn PanicPayload`.
- Panic payload extraction supports `&'static str` and `alloc::string::String`.
- The external C ABI symbol `sys_panic(msg_ptr: *const u8, len: usize) -> !` is the zkVM integration point.

## Control Flow

The function extracts the underlying panic payload, selects byte slices for string payloads, and returns early for non-string or empty messages. For a non-empty message, it declares `sys_panic` and calls it with the message pointer and length. The syscall is diverging and does not return.

## Dependencies

The file depends on `alloc::string::String`, `core::panic::PanicPayload`, and a platform-provided `sys_panic` symbol from the zkVM environment.

## Integration Points

`panic_abort::src/lib.rs` calls this function under `cfg(target_os = "zkvm")` from `__rust_start_panic`. It is tailored to RISC Zero's platform crate and syscall ABI.

## Risks

The message bytes are borrowed from the panic payload and must remain valid through the syscall. Non-string payloads produce no message. If the target environment fails to provide `sys_panic`, linking or runtime behavior will fail for zkVM abort panics.

## Test and Build Signals

zkVM target builds should compile this module only with `alloc` available. Runtime panic tests in the zkVM environment should observe `sys_panic` receiving the original string payload and non-string payloads falling back to normal abort behavior.
