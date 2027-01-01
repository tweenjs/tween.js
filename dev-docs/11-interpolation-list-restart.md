# 11 — Interpolation list growth on restart (#620)

## Problem

`Tween._setupProperties` rewrites an interpolation list in place, prepending
the starting value (`[100, 200]` becomes `[0, 100, 200]`). Setting the same
tween up again — via `startFromCurrentValues()`, `clone()`, or reusing the
target object passed to `to()` — prepended another starting value each time,
so the list grew without bound and the animated values drifted further from
the intended waypoints on every restart.

## Fix

A module-level `WeakMap` in `src/Tween.ts` remembers the original values for
each rewritten interpolation list. On a later setup, the list is rebuilt from
those originals with the new starting value instead of prepending to the
already-rewritten list. This preserves the existing behavior (including the
dynamic-mode test that expects the target array to gain the starting value)
while making repeated setup idempotent.

Regression test: "Interpolation list does not grow when restarted with
startFromCurrentValues" in `src/tests.ts`.

## Status

✅ Implemented
