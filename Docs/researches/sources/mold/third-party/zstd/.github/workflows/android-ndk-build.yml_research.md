# Research: sources/mold/third-party/zstd/.github/workflows/android-ndk-build.yml

Source group: `group-007433-1a411edca47d`
Grouped report: `Docs/researches/groups/group-007433-1a411edca47d_research.md`

## `sources/mold/third-party/zstd/.github/workflows/android-ndk-build.yml`
- **Purpose / configuration:** GitHub Actions workflow that validates Android cross-builds using NDK `27.0.12077973`. It installs JDK 17, Android SDK/NDK, exports LLVM toolchain binaries, then builds with `aarch64-linux-android21-clang`.
- **Integration / risks / notes:** Covers mobile/toolchain compatibility for the top-level `Makefile`. ABI relevance is strong: target triple, `AR/RANLIB/STRIP`, and Android API level `21` affect produced binaries. Risk is narrow target coverage: only one Android arch/API, and it builds but does not run tests.
