# GA6 chart report (20261218-014335)

`report.json` holds the exact daily revenue (whole dollars) for dates D01–D12 read from the
"Revenue observatory" bar chart, plus the assignment ID shown on the chart.

Each value was decoded from the chart's per-point tooltip image (a pixel-font PNG) and cross-checked
against the bar height bucket (value / 5000 rounded equals the bar bucket for all 12 dates).
See `extract.txt` for the method and script.
