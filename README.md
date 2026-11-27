# SignalWatch

Checkout sometimes times out, yet the status report says healthy. Help the on-call developer distinguish a slow successful call from an outage and see how many incidents occurred.

## Start the browser app

Run `python3 app.py` from the repository root using Python 3.9 or newer (Windows: `py -3 app.py`). Open http://127.0.0.1:8765. See [STUDENT-START.md](STUDENT-START.md) for the full setup.

## Issue 1 · Classify check results

A missing status means timeout. A non-2xx response means error. A 2xx response over 500 ms is slow. Other successes are healthy.

## Issue 2 · Report recent latency

Return maximum valid latency among the last three checks in chronological input order. Negative latency is invalid. Return None for an empty valid window.

## Issue 3 · Group failed checks

Given ordered booleans for a single endpoint (True means healthy), count distinct incidents. Open on the second consecutive failure, stay open until the next success.

## Your contribution

Fix the three workflows and build one original feature using HTML/CSS and Python. Keep the supplied tests intact and add regression tests. Follow [CONTRIBUTING.md](CONTRIBUTING.md) and the [issue briefs](ISSUES.md).
