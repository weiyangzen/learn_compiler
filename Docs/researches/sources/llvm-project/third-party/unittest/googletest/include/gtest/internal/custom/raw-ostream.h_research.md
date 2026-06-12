# Research: sources/llvm-project/third-party/unittest/googletest/include/gtest/internal/custom/raw-ostream.h

## Purpose

This LLVM-specific helper adapts types printable to `llvm::raw_ostream` so they can also participate in Google Test's `std::ostream`-based diagnostic printing. It is not a public testing API; it is a local bridge for LLVM unit tests.

## Important APIs/Data Structures

- `llvm_gtest::StreamSwitch<T, Enable>` is a trait that returns the original value by default.
- `llvm_gtest::printable(const T&)` delegates to `StreamSwitch<T>::printable`.
- `RawStreamProxy<T>` wraps a value and defines `operator<<` for `std::ostream` by constructing `llvm::raw_os_ostream` and streaming the wrapped value into it.
- A SFINAE specialization of `StreamSwitch` detects whether `llvm::raw_ostream& << const T&` is valid and returns a `RawStreamProxy<T>`.
- A separate specialization handles `std::optional<T>` when raw-ostream streaming is available for that optional type.

## Control Flow

For ordinary types, `printable(V)` returns `V` and Google Test's usual stream lookup handles printing. When LLVM support is enabled and SFINAE detects a raw-ostream insertion operator, `printable(V)` returns a proxy. Streaming that proxy to `std::ostream` constructs a temporary `llvm::raw_os_ostream` over the same stream and forwards the value to LLVM's stream operator.

## Dependencies

The default trait has no external includes. Under `!GTEST_NO_LLVM_SUPPORT`, the file includes `llvm/Support/raw_os_ostream.h`, `llvm/Support/raw_ostream.h`, `<optional>`, and `<ostream>`.

## Integration Points

`internal/custom/gtest-port.h` includes this header, making `llvm_gtest::printable` available to Google Test's printer implementation. It integrates LLVM's common `raw_ostream` idiom with the standard Google Test failure-message machinery.

## Risks

The detection expression deliberately avoids unwanted right-hand-side implicit conversions, but stream operator overload sets can still be subtle. The proxy holds a reference, so it must only be used in immediate streaming contexts. The optional specialization depends on `std::optional` availability and LLVM having an appropriate raw-ostream overload. Any unguarded LLVM include here would break non-LLVM configurations.

## Test/Build Signals

Compile coverage should include raw-ostream-printable LLVM types, normal `std::ostream` types, and types with risky implicit conversions. Runtime failure diagnostics should show the same content produced by LLVM's `raw_ostream` operator. Builds with `GTEST_NO_LLVM_SUPPORT` should avoid LLVM header dependencies.
