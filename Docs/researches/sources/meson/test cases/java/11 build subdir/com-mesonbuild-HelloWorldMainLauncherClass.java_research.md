# Research: sources/meson/test cases/java/11 build subdir/com-mesonbuild-HelloWorldMainLauncherClass.java

## Purpose
Provides a Java fixture for `11 build subdir` in Meson's Java test suite, covering class compilation, package layout, resource handling, code generation, linking, or JNI behavior.

## Important APIs/Data Structures
Package(s): `com.mesonbuild`. Class/interface name(s): `HelloWorldMainLauncherClass`. Method entry point(s): `main`.

## Control Flow
Meson passes this source to the Java compiler or jar builder declared by the companion build file. If a `main` method is present, the Meson test harness runs it; otherwise the class contributes to a library/jar used by another fixture.

## Dependencies
Depends on the JDK tools selected by Meson, package-relative source layout, generated Java sources when present, and companion native libraries for JNI cases.

## Integration Points
Integrated through the `11 build subdir` `meson.build` as a Java source or generated-source consumer. Package names and class names must match the path layout that Meson gives to `javac`.

## Risks
Common risks are package/path mismatches, stale generated sources, classpath ordering issues, and native library loading failures in JNI tests.

## Test/Build Signals
Build signal is successful `javac` or jar creation. Test signal is a zero-exit Java process, expected resource lookup, or successful JNI call depending on the case.
