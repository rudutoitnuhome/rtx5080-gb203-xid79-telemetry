# Fault 34 — 2026-08-12 07:05:55 SAST — captured 49 s after the Xid, showing all-ones config space

This capture ran **49 seconds after the Xid** — earlier than any other in the
series (fault 30's ran at ~103 s) — and it caught a state none of the later
captures show: **PCIe config space returning all-ones.**

    lspci.txt                      !!! Unknown header type 7f
    sysfs_current_link_speed.txt   Unknown
    sysfs_current_link_width.txt   63          (0x3F, all bits set)
    sysfs_power_state.txt          D0
    sysfs_aer_dev_correctable.txt  RxErr 0

Header type `0x7f`, width `0x3f`, speed unreadable: the device stopped answering
config-space reads entirely, while still electrically present (D0) and with AER
still clean.

## Read this before drawing conclusions

**This is very likely an early transient, not a worse or different failure
mode.** About ten minutes later the same box read `current_link_speed 32.0 GT/s`
and `current_link_width 16` again, with the GPU still lost — i.e. the all-ones
state recovered on its own while the GPU stayed dead. Every *other* capture in
this repo ran 100+ seconds after the Xid and saw a trained link (see
`../2026-08-11-fault30/`). The most likely reading is that config space is
briefly all-ones in the first minute and earlier captures simply missed the
window.

So the "link stays trained" observation that anchors the hardware case still
holds at the timescales everything else was measured at — but it is now known to
be **time-dependent**, not continuous from the instant of the fault. If the
window is ever available again, capture at 10 s / 60 s / 300 s offsets.

## Timeline

    xid-summary.txt   07:05:55  Xid 79 then Xid 154 (0x2 OS Reboot)
    uptime.txt        4 h 05 m to fault

The card was under load (a batch was running) when it died.

## Files and scrubbing

Same `capture_fault.sh` output set as fault 30. Hostname reduced to `gpubox`;
onboard NIC MAC and GPU PCIe Device Serial Number redacted; kernel/systemd
subsystem names left as boot noise.
