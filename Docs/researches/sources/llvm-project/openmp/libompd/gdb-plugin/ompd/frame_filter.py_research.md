# Research: sources/llvm-project/openmp/libompd/gdb-plugin/ompd/frame_filter.py

## Purpose
This Python module implements GDB frame filtering for OMPD-aware OpenMP debugging. It decorates backtraces with OpenMP task/parallel context and can continue worker-thread backtraces through generating/master threads.

## Important APIs/Data Structures
Classes include `OmpdFrameDecorator`, `OmpdFrameDecoratorThread`, and `FrameFilter`. The filter uses `gdb.frame_filters`, `FrameDecorator`, OMPD address-space/thread/task objects, `ompdModule` calls, and handles imported from `ompd_handles`.

## Control Flow
Decorators rewrite frame function display names, optionally annotating explicit tasks or parallel regions based on the `implicit-task-var` ICV. `FrameFilter.filter` passes frames through unless enabled. When enabled, `filter_frames` maps the current GDB thread to OMPD task frames, compares GDB stack pointers against OMPD enter/exit frame bounds, yields decorated user-relevant frames, and optionally switches to master/generating threads for continued backtraces.

## Dependencies
It depends on GDB's Python API, `ompd`, `ompdModule`, task/parallel/thread handle classes, stack-pointer register formatting, and OMPD task frame metadata.

## Integration Points
Registered into GDB by assigning `gdb.frame_filters[self.name] = self`. OMPD CLI commands can toggle `switched_on` and `continue_to_master` through `set_switch` and `set_switch_continue`.

## Risks
The code relies on parsing string forms of GDB frames/registers and broad `except` clauses in continuation traversal. Thread switching during filtering is complex and can be fragile across GDB versions or architectures with different stack register names.

## Test/Build Signals
Functional signals are `ompd bt on`, filtered `bt` output with task/parallel annotations, and `ompd bt on continued` successfully walking from worker threads to generating/master contexts.
