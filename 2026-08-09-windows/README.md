# 2026-08-09 Windows crash — GPU and PSU telemetry

Raw 2-second telemetry spanning the failure at **18:25:19 SAST**, captured on the
RTX 5080 box (Windows 11, driver 610.88, X870/9900X). This is the evidence behind
incident 26 in `../../incidents.json`, and the basis for excluding power as a
cause.

| file | source |
|---|---|
| `gpu-telemetry.csv` | `nvidia-smi --query-gpu=...` |
| `psu-telemetry.csv` | Corsair HX1000i over USB HID via `liquidctl status --json` |

Both were written by scheduled tasks with an fsync per row, so the samples
immediately before the crash survived the hard stop.

## What they show

The machine stopped at 18:25:19 and rebooted at 18:26:21. The last samples:

    GPU   98% util, 317 W, 66 degC, sm_clk 2842 MHz, pstate P0
          clocks_throttle_reasons.active = 0x0   (not power-capped, not thermal)

    PSU   +12V  12.000-12.047 V   (0.2% deviation; ATX tolerance is 5%)
          +12V  38 A peak, 466 W of 1000 W total  (46% load)
          VRM 52 degC, fan 0 rpm, no OCP trip, no shutdown

The card died at full boost on a rail that never moved.

**The PSU logger outlived the GPU by ~17 s.** Its final two rows carry
`liquidctl timeout` — the PSU's USB HID stopped answering while the logging
process was still alive and writing. So the USB/PCIe path went unresponsive
*before* the machine died; power was never interrupted. That mirrors the Linux
signature, where the card leaves a bus that stays electrically trained at
32GT/s x16.

## Reading the columns

`gpu-telemetry.csv` — `ts, gpu_util, mem_used_mib, temp_c, power_w, sm_clk,
mem_clk, pstate, throttle, cpu_pct, ram_used_gb`. `throttle` is
`clocks_throttle_reasons.active` as a bitmask; `0x4` is `SW_Power_Cap`, which
appears intermittently under normal boost behaviour and is **not** present in the
final samples.

`psu-telemetry.csv` — `ts, vrm_c, case_c, fan_rpm, vin_v, v12_v, v12_a, v12_w,
v5_v, v5_a, v5_w, v33_v, v33_a, v33_w, total_w, input_w, eff_pct, ocp_mode,
error`. Rows with a value in `error` are failed reads, not zero readings.

## Caveat

2-second sampling cannot see a microsecond transient, so a spike fast enough to
trip a MOSFET but invisible at this resolution is not formally excluded. An
actual OCP trip would collapse the rail or shut the unit down, and it does not
move.

Timestamps are South Africa Standard Time. The box clock was on Pacific time
earlier that day; it was corrected before this capture, and the two logs agree
with each other and with the Windows event log to within a second.
