# Research: sources/meson/test cases/common/247 deprecated option/meson_options.txt

## Purpose
This Meson option file defines project options consumed by the `247 deprecated option` test case for deprecated option. It exists to drive configuration branches or option validation in the adjacent `meson.build` files.

## Important APIs/Data Structures
Important data structures are Meson `option()` declarations. Option names are `o1`, `p1`, `c1`, `o2`, `p2`, `c2`, `o3`, `p3`, `c3`, `o4`, `p4`, `c4`, `... (22 total)` and declared types are `boolean`, `array`, `feature`, `string`.

## Control Flow
Meson loads these declarations before evaluating project build logic, making each option available through `get_option()` calls and command-line `-D` overrides. The options then influence target creation, dependency selection, assertions, or expected diagnostics.

## Dependencies
This file depends on Meson option parsing and the adjacent build definitions in `247 deprecated option`. Neighbor files in scope include `meson.build`, `test.json`.

## Integration Points
Integration occurs through `get_option()` use in the case build files, test JSON command-line options, or subproject option propagation.

## Risks
Renaming an option, changing its type, or changing defaults can invalidate the behavior under test and may make test JSON invocations or subproject option checks stop matching expectations.

## Test/Build Signals
Build signals are option parsing during `meson setup`, correct default and override values in configure output, and any associated assertion or test result in this case.
