# Daily revenue extraction

`report.json` holds the exact daily revenue (whole US dollars) for dates D01–D12 from the
interactive "Daily revenue" line chart, assignment `93884f0a7638f2a835da05cd`.

The chart shows exact values only as small PNG images of digits in its tooltip. The values were
read from those images and checked against the chart's point heights (each point's height bucket is
about value / 5000, rounded), and every value matched. See `extract.txt` for the method.
