# 2026-08-10 — fresh Windows install, same crash

Telemetry spanning a failure at **18:11:32 SAST** on a **completely new Windows 11
installation**: new OS, new user account, clean 610.88 driver, none of the prior
software state. It crashed in ~71 minutes with the identical bugcheck.

Evidence for incident 28 in `../../incidents.json`.

## Final samples before the crash

    GPU  18:11:32   99% util, 344.4 W, 68 degC, 2797 MHz, P0, throttle 0x4
    PSU  18:11:31   +12V 12.047 V @ 38.75 A, 504 W of 1000 W, VRM 43.75 degC

`throttle 0x4` is `SW_Power_Cap` — normal boost behaviour at 344 W on a 360 W
board. It is not a fault signal.

## The PSU logger outlived the GPU again

    18:11:31   last good PSU reading
    18:11:32   last GPU sample
    18:12:55   PSU logger writes "liquidctl timeout"   <- process alive, USB dead
    18:13:12   PSU logger writes "liquidctl timeout"
    18:14:44   resumed after reboot

The USB/PCIe path stops answering ~100 s before the machine dies, with the
logging process still running and writing rows. Identical to 2026-08-09.

## What this run eliminates

**OS and driver-installation state.** A brand new Windows install with a clean
driver fails the same way, in the same time, with the same bugcheck.

## What it does NOT test

A GPU firmware update was attempted beforehand, but `nvidia-smi` reports VBIOS
**98.03.6c.00.41** both before and after a reboot — unchanged from every earlier
reading. The flash did not take. A genuine VBIOS change remains untested.

## Peaks across the run

    GPU   362.6 W peak, 71 degC peak
    PSU   minimum +12V 11.969 V, peak +12V current 42.5 A
