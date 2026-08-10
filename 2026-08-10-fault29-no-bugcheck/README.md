# Fault 29 — 2026-08-10 20:05:15 — the GPU died and the machine did not

**This is the most informative capture in the series**, because for the first
time on Windows the host survived the fault. Every previous Windows capture ends
at a bugcheck, which truncates the telemetry and leaves open the question of
whether the crash took the GPU or the GPU took the crash. Here the OS kept
running, both loggers kept sampling, and we have continuous PSU data through and
after the event.

Same fresh Windows install as `../2026-08-10-fresh-install` (fault 28), rebooted
at 18:13:54. Survived 111 minutes.

## Timeline

| time | what |
|---|---|
| 18:13:54 | boot (after the fault-28 bugcheck) |
| 18:14:48 | GPU logging resumes |
| 20:05:12 | **last good GPU sample** — 100% util, 308.8 W, 65 degC, 2850 MHz, P0 |
| 20:05:13 | PSU: 12V current collapses 38.25 A -> 6.75 A |
| 20:05:15 | `nvidia-smi`: `No devices were found` |
| 20:05:19 | `watchdog.sys` writes WATCHDOG4400 / WATCHDOG4401 live kernel dumps |
| 20:05:21 | 10.5 GB full live kernel dump written |
| 20:07:54 | collected — `GPU is lost. Reboot the system to recover this GPU` |

**No bugcheck. No WHEA error. No TDR event. No System-log entry of any kind in
the 90 seconds around the fault.** The only trace the OS left is the live kernel
dump on disk.

## The load vanished; the rail did not

The two samples straddling the fault are the whole argument:

    20:05:11   12.047 V   38.25 A   456 W on +12V   470 W total
    20:05:13   12.094 V    6.75 A    80 W on +12V   102 W total

The current collapses by 31 A and **the voltage goes UP**. That is a load
disappearing, not a supply failing — a sagging or current-limiting PSU drops
voltage *before* current falls. There was no OCP trip and no ripple event.

Over the 111-minute run the +12V rail held **11.9688–12.0938 V** (spread 0.125 V,
mean 12.0327 V) across 2,328 samples, drawing up to 42 A, with the PSU peaking at
**524 W of its 1000 W rating** — 52% load.

## GPU state through the run

    power   max 361.7 W   mean 216.0 W
    temp    max 70 degC   mean 54.9 degC     (throttle point ~85 degC)
    sm_clk  max 2955 MHz  mean 2062 MHz
    util    mean 67.8%, 1,569 samples pinned at 100%

Throttle reasons across 2,352 samples: `0x0` (none) 1,877 times, `0x4`
(SW power cap, normal boost behaviour) 475 times, scattered evenly throughout
including minutes before the fault. **No thermal, no power-brake, no HW slowdown
flag ever appeared.** The card was at full boost on a clean rail when it stopped
existing.

## The bus stayed up

Captured live, while the GPU was still lost and before any reboot:

    NVIDIA GeForce RTX 5080
      Status     : OK
      Problem    : CM_PROB_NONE
      InstanceId : PCI\VEN_10DE&DEV_2C02&SUBSYS_1432196E&REV_A1\...
      CurrentLinkSpeed : 5 (Gen5)    CurrentLinkWidth : 16
    nvlddmkm state: Running / OK

Windows still enumerates the card at **Gen5 x16 with no problem code**, and the
kernel driver is still loaded and running — while `nvidia-smi` cannot get a
device handle. This is the exact Windows counterpart of the Linux capture where
`lspci -vv` read `Speed 32GT/s, Width x16` with the GPU dead. The link is fine;
the device behind it is not answering.

## What the live kernel dumps do and do not show

`WATCHDOG4400`/`WATCHDOG4401` were raised by `watchdog.sys` with `dxgkrnl.sys`
involvement — the video watchdog noticing the GPU stopped responding, four
seconds after the last good sample.

The 10.5 GB full dump carries a **documented** bugcheck code in its header:

    signature : PAGEDU64
    code      : 0x00000141   VIDEO_ENGINE_TIMEOUT_DETECTED
    param1    : 0xffffd504dd1d6320
    param2    : 0xfffff8055afc9fa0
    param3/4  : 0

`0x141` means a display engine failed to respond in time — the OS's own
independent confirmation of what the telemetry shows, from a completely
different mechanism than `nvidia-smi`. It is a much more specific finding than
fault 28's `0x133` (a generic DPC watchdog timeout).

**`param2` is documented as a pointer into the responsible device driver
module**, and it has now been resolved — see below.

`nvlddmkm.sys` appears in these dumps. **That is not evidence of anything**: the
string is one of 209 `.sys` names in the loaded-module list, and every one of
them is present on any running NVIDIA machine. An earlier incident write-up made
exactly this claim and it was retracted. Naming a faulting
component needs a symbolized `!analyze -v`, which has not been run.

## Symbolized analysis — done 2026-08-10 (`debugger/`)

Debugging Tools for Windows (cdb 10.0.26100.1742) were installed on the box and
both dumps analysed against `msdl.microsoft.com`. **Windows attributes both
Windows faults to the NVIDIA display driver.** That is stated first because it
is the strongest driver-side evidence in the series and must not be buried.

    fault 29 (0x141)   MODULE_NAME: nvlddmkm   IMAGE_NAME: nvlddmkm.sys
                       FAILURE_BUCKET_ID: LKD_0x141_IMAGE_nvlddmkm.sys
                       param2 -> nvlddmkm+0x1959fa0
                       (nvlddmkm spans fffff805`59670000-fffff805`609e5000)

    fault 28 (0x133)   MODULE_NAME: nvlddmkm   IMAGE_NAME: nvlddmkm.sys
                       FAILURE_BUCKET_ID: 0x133_ISR_nvlddmkm!unknown_function
                       PROCESS_NAME: GTA5_Enhanced.

**But the two attributions are not the same kind of claim.**

On fault 29 the driver is named by *ownership*, not by execution. There are
**zero `nvlddmkm` frames on the stack** — it is entirely Microsoft's own video
scheduler discovering the hardware made no progress:

    dxgmms2!VidSchiWorkerThread
      dxgmms2!VidSchiScheduleCommandToRun
        dxgmms2!VidSchiWaitForSchedulerEvents
          dxgmms2!VidSchiCheckHwProgress      <- notices no HW progress
            dxgmms2!VidSchiResetEngines
              dxgkrnl!TdrCollectDbgInfoStage1
                nt!DbgkWerCaptureLiveKernelDump

`param2` is the TDR "owner tag" — the driver that owns the engine that failed to
respond. For any NVIDIA GPU that stops answering, that value is `nvlddmkm` by
construction, whether the driver hung or the silicon did. TDR cannot distinguish
those two cases, and this stack shows the driver was not running at the time.

On fault 28 there *are* `nvlddmkm` frames, the first directly below
`nt!EtwWrite`. The frames beneath it are unreliable: their return addresses are
values like `0x1`, `0x4`, `0x8`, `0x14`, which are not code addresses — a
heuristic stack scan, because cdb could not load the driver image
(`Unable to load image ...nvlddmkm.sys, Win32 error 0n2`) and so has no unwind
data. NVIDIA does not publish symbols to `msdl.microsoft.com`, so
`nvlddmkm+offset` cannot be resolved further by anyone outside NVIDIA.

Note also that fault 28's `param3` resolves into **`nt`** (`ntkrnlmp.exe`,
`fffff802`f1600000-f2a50000`), confirming that earlier retraction
was correct.

## What the attribution is worth

Expect PNY to read `IMAGE_NAME: nvlddmkm.sys` as "driver problem, reinstall it".
The answers to that, all already in this repo:

- the identical fault occurs under **Linux** with a completely separate driver
  codebase — the open GPU kernel modules, across branches 580, 595 and 610;
- a **fresh Windows install with a clean driver** failed in 71 minutes (fault 28);
- when it fails the GPU **stops existing** — `nvidia-smi` loses the device handle
  while the PCIe link stays trained at Gen5 x16 and Windows still reports
  `CM_PROB_NONE`. A hung driver does not take the device handle with it;
- it dies at full boost, 66-73 degC, on a rail measured steady through three
  separate failures.

The defensible sentence is: *Windows attributes the engine timeout to the
display driver, which is what it does for any GPU that stops responding, and the
same card fails identically under an entirely independent driver stack on Linux.*

## Files

    gpu-telemetry.csv   4,119 rows, 2 s interval, fsync per row
                        (spans the previous boot too; this run starts 18:14:48)
    psu-telemetry.csv   4,098 rows, Corsair HX1000i via liquidctl
                        8 error rows total, none in the fault window

Full artefacts — the 6 MB fault-28 minidump, the four live kernel dumps, the
10.5 GB full dump and `System.evtx` — are retained offline (kernel dumps contain
memory contents and are not published; available to NVIDIA through a private
channel on request).
