# Research: sources/meson/mesonbuild/templates/javatemplates.py

## Purpose
Defines Java sample templates for Meson's initializer, including executable-style and library JAR examples with tests.

## Important APIs/Data Structures
Template strings include `hello_java_template`, `hello_java_meson_template`, `lib_java_template`, `lib_java_test_template`, and `lib_java_meson_template`. `JavaProject(ClassImpl)` binds `source_ext='java'`.

## Control Flow
The module is declarative. `ClassImpl` creates capitalized Java class files and formats Meson `jar()` targets and tests.

## Dependencies
Imports `ClassImpl`. Generated Meson code uses the `java` language, `jar`, `test`, `declare_dependency`, and dependency override mechanisms.

## Integration Points
Selected by `samplefactory._IMPL['java']` for Java project initialization.

## Risks
Class names are simple sanitized/capitalized tokens and do not manage packages. Java runtime/JDK availability is external. Library/test linkage depends on Meson's Java target behavior.

## Test/Build Signals
Generated Java samples should build JARs and run the generated test JAR. Tests should verify class names, main class properties, and dependency override output.
