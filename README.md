# TDS GA6 - The chart without a CSV

`report.json` holds the exact daily revenue extracted from my interactive GA6 chart:
`assignment` is the ID shown on the chart and `values` maps each date code to a
whole-dollar integer.

It was produced unattended by an AI agent (Python + Playwright headless Chromium +
an LLM) that watches the GA6 page, opens the chart when the question goes live,
extracts the numbers from the chart's own data / rendered elements, commits these
three files together and submits the commit permalink.

`extract.txt` contains the extraction code that produced this report and the agent
instructions needed to reproduce it. No sign-in links, tokens or emails are stored here.
