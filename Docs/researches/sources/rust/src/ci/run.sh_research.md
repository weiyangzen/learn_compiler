# Research: sources/rust/src/ci/run.sh

## Purpose
This is the main Rust CI build runner inside host or Docker environments. It prepares user context, configures bootstrap options from CI environment variables, runs `configure`, prepares the build, executes the requested build/test command, and prints cache stats.

## Important APIs/Data Structures
Important environment inputs include `CI_JOB_NAME`, `LOCAL_USER_ID`, `RUST_CONFIGURE_ARGS`, `DEPLOY`, `DEPLOY_ALT`, `EXTERNAL_LLVM`, `NO_*` toggles, `ENABLE_GCC_CODEGEN`, `SCRIPT`, `RUST_CHECK_TARGET`, and `CODEGEN_BACKENDS`. It sources `src/ci/shared.sh` for platform and channel helpers.

## Control Flow
The script optionally re-execs as a matching non-root user, enables core dumps and stack-limit workaround, builds `RUST_CONFIGURE_ARGS`, sets release channel, starts sccache, removes `bootstrap.toml`, runs `$SRC/configure`, `make prepare`, prints CPU/memory info, then either executes `$SCRIPT` or runs `make -j$ncpus $RUST_CHECK_TARGET`. A trap runs a clock drift check on exit.

## Dependencies
It depends on shell tools, Rust checkout layout, `configure`, Make, sccache, curl for date checking, and platform-specific system info commands.

## Integration Points
`run-build-from-ci.sh` invokes this for non-Docker or Docker-inner builds. Job variables from `jobs.yml` feed the configure and script behavior.

## Risks
This script centralizes many CI policy branches; environment variable interactions can be subtle. Incorrect deploy/test settings can change assertions, codegen backends, downloaded LLVM/GCC behavior, or artifact compression.

## Test/Build Signals
Signals are successful configure, `make prepare`, build/test command completion, clock drift output, system info group, and sccache stats.
