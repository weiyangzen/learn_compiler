# Research: sources/rust/compiler/rustc_target/src/spec/base/hurd_gnu.rs

## Purpose
Defines the GNU-environment wrapper for Hurd target options.

## Important APIs/Data Structures
Exposes `opts() -> TargetOptions`, setting `env: Gnu` over `base::hurd::opts()`.

## Control Flow
Returns a struct update expression that inherits Hurd defaults and overrides the environment.

## Dependencies
Depends on `Env`, `TargetOptions`, and `base::hurd`.

## Integration Points
Concrete Hurd GNU targets use this to avoid repeating Hurd base settings.

## Risks
Behavior depends entirely on `base::hurd`; changes there propagate here.

## Test/Build Signals
Hurd GNU target option snapshot/build tests should confirm `env=gnu` plus inherited Hurd settings.
