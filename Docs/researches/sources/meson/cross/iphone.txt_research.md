# Research: sources/meson/cross/iphone.txt

## Purpose
Defines a Meson machine file for darwin on aarch64. It tells Meson which tools, machine identity, built-in options, and properties to use for this target environment.

## Important APIs/Data Structures
Important sections are binaries, built-in options, properties, host_machine. Binaries declared: c, cpp, objc, objcpp, ar, strip. Built-in options: c_args, cpp_args, c_link_args, cpp_link_args, objc_args, objcpp_args. Properties: root, has_function_printf, has_function_hfkerhisadf.

## Control Flow
During `meson setup --cross <file>` or related test invocations, Meson parses the INI-like machine file, resolves compiler/linker binaries, applies built-in option defaults, records host/target machine identity, and uses properties such as `needs_exe_wrapper`, `root`, or function availability to guide configure checks.

## Dependencies
Depends on Meson's machine-file parser and on the named toolchain binaries being installed at the declared paths or discoverable through PATH. Some entries also depend on Wine, Node, Xcode SDKs, CUDA, or vendor toolchains.

## Integration Points
Integrates with CI cross-test JSON wrappers and workflows that pass `--cross`, plus compiler detection and dependency lookup logic inside Meson.

## Risks
Risks include hard-coded absolute paths, vendor toolchain version drift, missing exe wrappers for runnable tests, stale CPU/system names, and options that only work for a narrow compiler version.

## Test/Build Signals
Signals are successful `meson setup` with this cross file, compiler sanity checks, configure-time function checks matching declared properties, and the cross test subsets selected by adjacent JSON descriptors or CI jobs.
