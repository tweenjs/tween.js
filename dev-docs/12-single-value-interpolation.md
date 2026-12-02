# Single-value interpolation

A list with one control value describes a constant path. `Interpolation.Linear` and `Interpolation.CatmullRom` return that value for every progress value, including easing overshoot. This matches `Interpolation.Bezier` and the single-point behavior of `CatmullRomCurve`.

✅ Implemented
