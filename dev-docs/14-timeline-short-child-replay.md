# 14 — Timeline short child replay

**Date:** 2026-12-21

On a replay, a child retained the marker from its previous playback. The
restart path only re-entered it while the playhead was inside its interval,
so a frame that crossed the entire clip skipped its end value and completion
callback. A zero-duration clip could never meet that condition.

Reset the per-entry marker on each successful `Timeline.start()`. A new run
still starts children lazily at their offsets, but an update that reaches or
passes a due child's interval can apply its final value. Tween's cached start
values, the timeline's cycle boundary and the in-run scrub-back path are
unchanged.

The tests cover a frame crossing a 20 ms child and an update landing exactly
at a zero-duration child's offset, including no extra callback on a subsequent
update in the same cycle.

**Status:** ✅ Implemented
