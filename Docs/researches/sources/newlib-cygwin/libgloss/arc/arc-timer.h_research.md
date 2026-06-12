# Research: sources/newlib-cygwin/libgloss/arc/arc-timer.h

## Purpose

`arc-timer.h` declares the public ARC timer helper API.

## Important APIs and Data Structures

The header exports `_arc_timer_default_present()`, `_arc_timer_default_read()`, and `_arc_timer_default_reset()`.

## Control Flow

Consumers include the header and call the default-timer helpers without knowing auxiliary register numbers or the selected timer index.

## Dependencies

It depends only on the corresponding implementation in `arc-timer.c`.

## Integration Points

The header integrates hostlink clock code and setup code with the shared timer abstraction.

## Risks

The API intentionally exposes only the default timer; adding multi-timer behavior requires coordinated implementation changes.

## Test and Build Signals

Build signals are matching prototypes and definitions. Runtime signals are produced by users such as `_clock` and `_setup_low_level`.
