# 2026-08-09/10 — NVIDIA overlay fully disabled, still crashes

Telemetry spanning the test of whether NVIDIA's overlay stack was causing the
crashes. It was not. Evidence for incident 27 in `../../incidents.json`.

## What was disabled

    NvContainerLocalSystem            stopped + disabled   <- the actual parent
    nvagent                           stopped + disabled
    NVIDIA App SelfUpdate task        disabled
    OverlayEnabled = 0                three registry locations
    overlay processes                 0, verified over a 45 s hold

`NVDisplay.ContainerLocalSystem` was deliberately left running — that is the
display driver container, not the overlay. Stopping it breaks the GPU.

Note the first attempt disabled only `nvagent`, and the overlay respawned within
minutes. Check the process count after a hold rather than trusting the service
state.

## Result

Timeline from telemetry gaps (more reliable than the Windows event log here,
which was muddled by correcting the box clock from Pacific to SAST mid-run):

    18:22 -> 18:25   crash (analysed separately, see ../2026-08-09-windows/)
    18:26 -> 20:21   ran 115 min, then crashed
    (down 7.8 h overnight)
    04:07 -> 04:07   crash          (4.0 min outage)
    04:11 -> 05:19   ran 68 min, then crashed  (3.7 min outage)
    05:23 -> ...     back up

Longest clean stretch with the overlay completely down: **115 minutes**, against
a 263 minute target set by the longest previously-observed crashed interval.

## Peaks across the run

    GPU   363.5 W peak, 73 degC peak
    PSU   minimum +12V 11.969 V  (0.26% below nominal; ATX tolerance is 5%)
          peak +12V current 42.25 A on a 1000 W unit

Power remains excluded by measurement.

## Why this test could never have found the root cause

There is no NVIDIA overlay on Linux. 21 of the Xid 79 faults happened there under
pure CUDA compute with no overlay in existence. The test was about ruling out a
Windows-side aggravator, not about explaining the fault series.
