# GA6 chart report (20261219-024629)

`report.json` holds the exact daily revenue (whole dollars) for dates D01-D12 read from the
"Revenue observatory" bar chart (assignment c384ed102a1749701e7d2cd4).

Each value was decoded from the chart's per-point tooltip image (a 5x7 pixel-font PNG scaled 3x)
and cross-checked against the bar height bucket: round(value / 5000) equals the bucket for all 12 dates.
See `extract.txt` for the method and the scripts.
