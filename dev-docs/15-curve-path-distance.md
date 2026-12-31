## CurvePath distance mapping

A path from (0, 0) to (1, 0) to (1, 2) has length 3. With 200 uniform
samples, the corner falls between two samples. Measuring the straight line
between them cuts across the corner and gives a total of about 2.996.
The inherited `getUtoTmapping(0, path.getLength())` then searched past
the last sample and returned `NaN`.

`CurvePath.getUtoTmapping` now locates the requested distance using the
same child lengths as `getLength` and `getPoint`. The child maps its local
distance to its own parameter, which the path scales back into the child's
share of the full parameter range. This also handles a short Bézier segment
that fits entirely between two path samples.

✅ Implemented
