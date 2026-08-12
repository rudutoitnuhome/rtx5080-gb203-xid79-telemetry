# Fault 30 — 2026-08-11 15:06:57 SAST — the Linux "link stays trained" capture

The first **Linux** live-fault capture in this repo. Everything else here is
Windows-side; this is the same card, same fault, from the other operating system,
captured while the GPU was dead and before any reboot.

Its value is the single fact the whole RMA case turns on:

    sysfs_current_link_speed.txt   32.0 GT/s PCIe
    sysfs_current_link_width.txt   16
    sysfs_aer_dev_correctable.txt  RxErr 0  BadTLP 0 ...
    nvidia-smi.txt / nvidia-smi-q.txt  "GPU is lost"  (rc=6)

**The PCIe link is still fully trained at Gen5 x16 with the GPU dead, and there
is not one AER event.** A failing connector, riser, or link-level power problem
logs correctable errors first and drops the link. This card disappears
atomically with the link untouched — the device stopped answering, the link did
not fail.

## Timeline

    xid-summary.txt   15:06:57  Xid 79  "GPU has fallen off the bus"
                      15:06:57  Xid 154 recovery action 0x2 (OS Reboot)
    uptime.txt        4 h 06 m to fault

## What the kernel logged

`dmesg.txt` / `journal-kernel.txt` show the GSP RPC channel dying first —
hundreds of `_issueRpcAndWait: rpcSendMessage failed ... fn 76` — then the Xid.
All-ones MMIO (`Consistently Bad TimeLo value ffffffff`) confirms the device was
already off the bus, so the RPC timeout is a consequence, not the cause.

## Files

Raw output of `capture_fault.sh`, run on the box while the fault was live:
`nvidia-smi` (+ `-q`), `lspci -vv` and `lspci -tv`, `dmesg`, two hours of kernel
journal, `meminfo`, driver params, and sysfs link speed / width / power-state /
AER counters.

## Scrubbing

Hostname reduced to `gpubox`; the onboard NIC MAC and the GPU's PCIe Device
Serial Number redacted. Kernel/systemd keyring and credential *subsystem* names
(`Key type ... registered`, `systemd-creds.socket`, the public kernel-build and
Secure-Boot key fingerprints) are untouched — they are boot noise, not secrets.
