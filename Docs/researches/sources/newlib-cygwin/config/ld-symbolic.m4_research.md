# Research: sources/newlib-cygwin/config/ld-symbolic.m4

## Purpose

`ld-symbolic.m4` detects GNU linker support for symbol-binding flags used when building shared libraries. It computes flags for `-Bsymbolic-functions` and, when available, `--dynamic-list-cpp-new`.

## Important APIs and Data Structures

- `ACX_PROG_LD_GNU_SYMBOLIC` computes `SYMBOLIC_LDFLAGS`.
- `ACX_PROG_LD_GNU_DYNAMIC_LIST_CPP_NEW` computes `DYNAMIC_LIST_CPP_NEW_LDFLAGS`.
- Cache variables are `acl_cv_prog_gnu_ld_symbolic` and `acl_cv_prog_gnu_ld_dynamic_list_cpp_new`.

## Control Flow

The first macro requires GNU ld detection and scans `$LD --help` for `Bsymbolic-functions`. If supported, it sets `SYMBOLIC_LDFLAGS="-Wl,-Bsymbolic-functions"`. The second macro requires the first, only proceeds for GNU ld with symbolic support, scans for `dynamic-list-cpp-new`, and combines that flag with the symbolic flags.

## Dependencies

It depends on `AC_LIB_PROG_LD_GNU` from `lib-ld.m4`, the `LD` program, `with_gnu_ld`, and GNU ld help output.

## Integration Points

Runtime libraries can use the computed flags in shared-library link commands to bind internal functions while preserving C++ allocation/deallocation symbol behavior through a dynamic list.

## Risks

The checks parse `ld --help` text, so wrappers or localized/unusual linker help output can misdetect support. The dynamic-list flag is only enabled when symbolic support is also present, matching intended usage but hiding standalone support.

## Test and Build Signals

Configure should cache and report both linker feature checks. Shared-library link lines should include these flags only on GNU ld variants that accept them, and link tests should not fail with unsupported `-Wl` options.
