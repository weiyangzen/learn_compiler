# Research: sources/newlib-cygwin/config/gthr.m4

## Purpose

`gthr.m4` maps a GCC thread model name to the corresponding `gthr` header path. This lets configure-generated Makefiles include or install the right thread abstraction header for the selected target.

## Important APIs and Data Structures

- `GCC_AC_THREAD_HEADER([thread_model])` is the only macro.
- `thread_header` is the substituted output variable.
- Recognized models include `aix`, `dce`, `lynx`, `mipssde`, `posix`, `rtems`, `single`, `tpf`, `vxworks`, and `win32`.

## Control Flow

The macro uses a shell `case` over the passed thread model and assigns a header path such as `gthr-posix.h`, `gthr-single.h`, or a target-specific `config/.../gthr-*.h` file. It then exposes `thread_header` with `AC_SUBST`.

## Dependencies

The file depends only on Autoconf substitution and the convention that the GCC source tree contains the referenced `gthr` headers. The caller is responsible for passing a valid thread model.

## Integration Points

GCC runtime and support-library configure scripts can use the substituted `thread_header` in generated headers or Makefiles. The mapping connects configure thread selection to source-tree include paths.

## Risks

Unknown thread models leave `thread_header` unset because there is no default or error branch. Adding a new thread model elsewhere without updating this table can produce broken generated files or missing includes.

## Test and Build Signals

A configure run for a known thread model should substitute the expected `thread_header`. The build signal is successful compilation of code including the selected `gthr` header for that target.
