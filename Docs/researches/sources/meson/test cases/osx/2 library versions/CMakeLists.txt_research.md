# Research: sources/meson/test cases/osx/2 library versions/CMakeLists.txt

## Purpose
This text/config file belongs to the `2 library versions` fixture in the `osx` Meson test family. It is a small data/configuration input consumed by scripts, install checks, or Meson fixture logic.

## Important APIs/Data Structures
Important data structures are plain-text records, expected content, or script input lines. Parsed identifiers or records include `cmake_minimum_required(VERSION 3.6.0)`, `project(dylibversion C)`, `# This file is here for debugging purposes to easily compare how`, `# CMake does it.`, `# libnoversion.dylib`, `add_library(noversion SHARED lib.c)`, `# libonlysoversion.dylib -> libonlysoversion.5.dylib`, `# libonlyversion.1.4.5.dylib`, `# -current_version 1.4.5`, `add_library(onlyversion SHARED lib.c)`, `set_target_properties(onlyversion PROPERTIES VERSION 1.4.5)`, `# libonlysoversion.6.dylib`, `# -compatibility_version 6.0.0`, `add_library(onlysoversion SHARED lib.c)`, `set_target_properties(onlysoversion PROPERTIES SOVERSION 6)`, `# libsome.1.4.5.dylib`, `# libsome.6.dylib -> libsome.1.4.5.dylib`, `# libsome.dylib -> libsome.6.dylib`, plus 3 more.

## Control Flow
The file is declarative data and has no internal execution. Control flow comes from the Meson target, script, Cargo translator, linker, or test harness that reads it.

## Dependencies
It depends on the companion fixture files that reference this path and on the consumer tool's parser for this file format. Content-sensitive consumers may also depend on exact spelling, line order, or relative paths.

## Integration Points
Integration points include Meson source lists, configure-file inputs, install expectations, Cargo package resolution, or linker/module-definition handling in the same fixture.

## Risks
Risks include stale expected content, parser/schema drift, path sensitivity, and platform-specific interpretation by linkers or Cargo-compatible tooling.

## Test/Build Signals
The signal is indirect: the consuming Meson build step, script, linker, or harness check must complete successfully and observe the expected content from this file.
