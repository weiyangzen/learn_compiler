# Research: sources/rust/library/portable-simd/crates/core_simd/webdriver.json

## Purpose
Configures browser WebDriver execution for portable-simd wasm tests by enabling WebAssembly SIMD in Chrome.

## Important APIs/Data Structures
The JSON object sets `goog:chromeOptions.args` to include `--enable-features=WebAssemblySimd`.

## Control Flow
There is no runtime code. Test infrastructure reads this capability file when launching Chrome for wasm-bindgen tests.

## Dependencies
Depends on Chrome/Chromedriver honoring the `goog:chromeOptions` capability and on wasm tests being configured to run in a browser.

## Integration Points
Supports the `wasm_bindgen_test` paths used by several portable-simd tests in this subset. It is part of test harness configuration rather than crate code.

## Risks
Browser flag names and default WebAssembly SIMD support can change. If ignored or removed, wasm SIMD tests may fail to run or silently exercise a different browser feature configuration.

## Test/Build Signals
Useful signal is successful wasm browser test startup with SIMD enabled. JSON syntax errors or unsupported capabilities surface during WebDriver test setup.
