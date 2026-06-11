# Research: sources/perfetto/gn/standalone/libc++/libc++.gni

Source group: `group-007461-f2770256ffd7`
Grouped report: `Docs/researches/groups/group-007461-f2770256ffd7_research.md`

## `sources/perfetto/gn/standalone/libc++/libc++.gni`
- Declares `use_custom_libcxx` and `custom_libcxx_is_static`, defaulting custom libc++ on hermetic Linux clang non-WASM builds and disabling static mode under sanitizers. Also exports `libcxx_prefix` and `libcxxabi_prefix`.
- This file encodes the policy reasons for checked-in libc++: sanitizer instrumentation compatibility and inconsistent Linux `libstdc++` availability. Study note: sanitizer/toolchain logic here directly feeds the `BUILD.gn` config above.
