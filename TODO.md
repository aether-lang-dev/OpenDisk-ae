# TODO

## Incremental rescan on Linux and Windows

`spec/spec_incremental_rescan.ae` reports "0 passing" on Linux (seen on
ae-x64 under Xvfb, Aether 0.949.0, 2026-11-28). That is a deliberate skip, not
a failure: the spec calls `spec.skip_all_if` off macOS because the only
filesystem watcher is FSEvents (`opendisk/watch_mac`). Every other platform
links the `watch_none` stub, whose `watch_available()` is 0, so nothing picks
up a change made on disk and the list only updates on a manual Rescan.

To do: a Linux watcher (inotify) and a Windows one
(`ReadDirectoryChangesW`) behind the same `od_watch` interface, then lift the
platform gate in the spec and in `opendisk/.build.ae` so the spec runs, and
passes, on all three. Until then the incremental-merge path
(`merge_changed_paths`, `finish_incremental`) is exercised only on macOS.
