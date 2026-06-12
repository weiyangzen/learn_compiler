# Research: sources/meson/test cases/common/196 subproject with features/meson_options.txt

## Purpose
This Meson option file defines project options consumed by the `196 subproject with features` test case for subproject with features. It exists to drive configuration branches or option validation in the adjacent `meson.build` files.

## Important APIs/Data Structures
Important data structures are Meson `option()` declarations. Option names are `use-subproject`, `disabled-subproject`, `auto-sub-with-missing-dep` and declared types are `feature`.

## Control Flow
Meson loads these declarations before evaluating project build logic, making each option available through `get_option()` calls and command-line `-D` overrides. The options then influence target creation, dependency selection, assertions, or expected diagnostics.

## Dependencies
This file depends on Meson option parsing and the adjacent build definitions in `196 subproject with features`. Neighbor files in scope include `meson.build`, `nothing.c`, `subprojects/auto_sub_with_missing_dep/meson.build`, `subprojects/disabled_sub/lib/meson.build`, `subprojects/disabled_sub/lib/sub.c`, `subprojects/disabled_sub/lib/sub.h`, `subprojects/disabled_sub/meson.build`, `subprojects/sub/lib/meson.build`, `subprojects/sub/lib/sub.c`, `subprojects/sub/lib/sub.h`, `subprojects/sub/meson.build`.

## Integration Points
Integration occurs through `get_option()` use in the case build files, test JSON command-line options, or subproject option propagation.

## Risks
Renaming an option, changing its type, or changing defaults can invalidate the behavior under test and may make test JSON invocations or subproject option checks stop matching expectations.

## Test/Build Signals
Build signals are option parsing during `meson setup`, correct default and override values in configure output, and any associated assertion or test result in this case.
