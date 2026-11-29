# Closed CatmullRom interpolation overshoot

Elastic easing can produce progress greater than one. On closed interpolation
lists with enough control points, the unwrapped point index runs beyond the
array, so a tween's position becomes `NaN`. Negative progress below minus one
has the same problem.

Normalize closed-path progress modulo one before selecting the segment. The
existing interpolation formula then samples the same loop for every cycle.
Open-path extrapolation is unchanged.

Regression coverage checks positive and negative extra cycles and an actual
closed-path tween using `Easing.Elastic.Out` across its entire duration.

Status: ✅ Implemented
