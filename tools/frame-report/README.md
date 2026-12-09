# Compare frame timing windows

Run with Python 3.9 or newer. Give the log, a start (inclusive), an end
(exclusive) and a new output stem. Use the same scene and settings for each run.

    python frame_report.py run.log 2026-01-01T09:00:00-03:00 2026-01-01T12:02:00Z sample
    python -m unittest

You can also pass the ZIP produced by `larp zip-logs` directly. If it contains
one run log under `logs/` or `bin/logs/`, the reporter reads it automatically.
With several logs, it lists their paths. Choose the run you want with `--log-entry`.

    python frame_report.py larp-logs-42.zip 2026-01-01T09:00:00-03:00 2026-01-01T12:02:00Z sample --log-entry logs/play.log

This example selects two minutes starting at noon UTC. Both boundaries and
the presentation summary timestamps must include `Z` or a numeric offset
such as `+05:30`. Fractions of a second may contain up to six digits. The
tool compares instants in UTC and writes UTC timestamps ending in `Z`.
It rejects missing offsets, invalid timestamps and empty or reversed intervals.

The CSV keeps individual reports, selected by the timestamp of the presentation
summary. The JSON gives FPS from frame-weighted milliseconds, the median of
window P95 values and the largest reported interval. A full-run P95 cannot be
reconstructed from window percentiles. Boundaries select whole reports.

Optional GPU columns need `LARP_CARD_TIMES=1` and a matching frame count.
The logger lists only the heaviest zones. A missing zone stays unknown and
coverage counts reports containing each metric. Queue waits may overlap.

When the log includes the card-memory summary, the CSV also records per-window
VRAM and shared GPU-memory use and budgets. The JSON reports peak VRAM and
shared-memory use, their peak budget percentages, and per-field coverage.
