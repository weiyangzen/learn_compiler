# Research: sources/mold/third-party/tbb/cmake/android/device_environment_cleanup.cmake

Source group: `group-007394-3b40bb833607`
Grouped report: `Docs/researches/groups/group-007394-3b40bb833607_research.md`

## `sources/mold/third-party/tbb/cmake/android/device_environment_cleanup.cmake`
Android helper script that imports `environment.cmake` and removes `${ANDROID_DEVICE_TESTING_DIRECTORY}` from the device. It is a cleanup hook for Android test runs. Main risk is the destructive `rm -rf` on a computed path.
