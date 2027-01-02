# Delay in cloned tweens

`Timeline.clone()` copies each entry's duration, including its initial delay.
The child must keep that delay too. Otherwise a 100 ms tween with a 50 ms
delay starts immediately in the copy and finishes 50 ms before its entry ends.

`Tween.clone()` copies `_delayTime` along with `_duration`. The timeline test
checks both the child's total duration and its progress at 75 ms.

✅ Implemented
