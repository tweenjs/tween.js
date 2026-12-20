# 13 — Timeline restart at a later time

**Date:** 2026-12-20
**Status:** ✅ Implemented

## Problem

[02](02-timeline-restart-boundary-alignment.md) made `Timeline.start(time)` snap
`_startTime` to the stored `_nextStartTime` (the ideal end of the previous
cycle) whenever `time >= _nextStartTime`. That is right for a loop that
restarts in the same frame that finished the timeline (the frame time
overshoots the boundary by less than a frame). It is wrong for any later
restart, for example a button that replays the animation seconds after it
finished:

```js
const tl = new Timeline().add(new Tween(obj).to({x: 100}, 1000))
tl.start(0)
tl.update(1000) // finishes, _nextStartTime = 1000
tl.start(5000) // _startTime became 1000, not 5000
tl.update(5000) // local time 4000: completes immediately, onComplete fires
```

The replay never plays, and `onComplete` fires again right away.

## Fix

`start()` only snaps when the caller's time is between the stored boundary and
the time of the update that finished the timeline (`_lastUpdateTime`). A time
before the boundary is still a scrub-back, and a time after the finishing
update is a genuinely later restart that begins at that time.

## Affected code

| File              | Change                                     |
| ----------------- | ------------------------------------------ |
| `src/Timeline.ts` | Bound the boundary snap in `start()`       |
| `src/tests.ts`    | Later-restart and same-frame-restart tests |
