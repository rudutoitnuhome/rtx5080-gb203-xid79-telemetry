# RTX 5080 (GB203) fall-off-the-bus telemetry

Raw instrumented captures of the Blackwell "GPU has fallen off the bus" failure
(`Xid 79` on Linux; bugcheck `0x133` / LiveKernelReport `0x141` on Windows) on
**one card**: a PNY GeForce RTX 5080, GB203, `10de:2c02`, `SUBSYS_1432196E`,
VBIOS `98.03.6C.00.41` (unchanged across every capture).

Published as supporting data for
[NVIDIA/open-gpu-kernel-modules#1151](https://github.com/NVIDIA/open-gpu-kernel-modules/issues/1151)
(the no-AER / firmware sub-case) and a corresponding NVIDIA developer forums
report referencing internal bug **6426268**.

The card has failed **36 times since 2026-07-30** across two complete platforms
(Z390/i9-9900K/DDR4/PCIe Gen3 and X870/Ryzen 9 9900X/DDR5/PCIe Gen5), four
driver builds (Linux open kernel modules 580.173.02 / 595.84 / 610.43.02,
Windows 610.88), and three OS installs (Ubuntu 26.04, Windows 11 twice — one
completely fresh). The Windows captures carry independent 2-second PSU-rail
telemetry; the Linux captures (`2026-08-11-fault30`, `2026-08-12-fault34`) are
live `lspci`/sysfs reads taken while the GPU was off the bus but the host still
ran — the same failure from the other OS.

## Captures

| directory | what it shows |
|---|---|
| `2026-08-09-windows/` | first instrumented Windows failure — bugcheck `0x133`, GPU at 317 W / 66 °C / full boost, rail 12.000 V at death |
| `2026-08-09-overlay-disabled/` | failure with the NVIDIA container/overlay stack fully stopped — eliminates the overlay as a factor |
| `2026-08-10-fresh-install/` | failure 71 minutes after first boot of a **brand-new Windows install** — eliminates OS/driver-install state |
| `2026-08-10-fault29-no-bugcheck/` | **the key capture**: GPU fell off the bus and the host survived — telemetry runs *through and past* the death-second. Includes symbolized `!analyze -v` outputs in `debugger/` |
| `2026-08-11-fault30/` | **first Linux capture** — PCIe link still trained at Gen5 x16 with the GPU dead, zero AER; the observation the hardware case rests on |
| `2026-08-12-fault34/` | Linux capture taken 49 s after the Xid, showing **all-ones config space** (`Unknown header type 7f`) — read its README: most likely an early transient, not a worse failure mode |

Each directory has its own `README.md` with the timeline, the samples straddling
the fault, and per-capture caveats (including clock-reference notes — the box
clock was corrected from Pacific to SAST partway through 2026-08-09).

## Methodology

- **`gpu-telemetry.csv`** — `nvidia-smi` polled every 2 s by a PowerShell
  scheduled task (survives session disconnects), flushed per row. Columns:
  `ts, gpu_util, mem_used_mib, temp_c, power_w, sm_clk, mem_clk, pstate,
  throttle, cpu_pct, ram_used_gb`. `throttle` is
  `clocks_throttle_reasons.active` as a hex bitmask (`0x0` none, `0x4`
  SW power cap — normal boost governor behaviour, not a fault flag).
  Rows reading `No devices were found` mark the GPU vanishing while the host
  still runs.
- **`psu-telemetry.csv`** — Corsair HX1000i sampled every 2 s over USB HID via
  `liquidctl`, flushed per row, self-reinitialising. Columns:
  `ts, vrm_c, case_c, fan_rpm, vin_v, v12_v, v12_a, v12_w, v5_v, v5_a, v5_w,
  v33_v, v33_a, v33_w, total_w, input_w, eff_pct, ocp_mode, error`. A non-empty
  `error` column marks a failed read (not a zero reading); there are none in any
  fault window.
- The PSU logger runs on the host side and **keeps sampling after the GPU
  dies** — it is the instrument that shows the +12 V rail *rising* as 31 A of
  GPU load vanishes (see `2026-08-10-fault29-no-bugcheck/README.md`), excluding
  supply sag by direct measurement.
- `debugger/` holds `cdb` (10.0.26100.1742) `!analyze -v` output against
  Microsoft public symbols for the `0x133` minidump and the `0x141` live kernel
  dump. NVIDIA publishes no symbols, so `nvlddmkm` frames appear as
  module+offset; the READMEs discuss what the attributions do and do not mean.

Kernel/memory dumps themselves are **not** published (they contain memory
contents). They are retained and available to NVIDIA through a private channel.

## Reading the headline capture in 30 seconds

`2026-08-10-fault29-no-bugcheck/`, samples straddling 20:05 SAST:

```
gpu-telemetry.csv   20:05:12   100 % util, 308.8 W, 65 °C, 2850 MHz, P0, throttle 0x0
gpu-telemetry.csv   20:05:15   "No devices were found"
psu-telemetry.csv   20:05:11   +12V 12.047 V   38.25 A   456 W
psu-telemetry.csv   20:05:13   +12V 12.094 V    6.75 A    80 W
```

Full boost, cool, clean rail — then the device stops existing between two
samples, the load disappears, and the voltage goes *up*. No AER, no WHEA, no
TDR event, no System-log entry; Windows still enumerated the card at Gen5 x16
with `CM_PROB_NONE` while `nvidia-smi` had no device handle.

## License

Data and text in this repository: CC0 1.0 (public domain). Use freely; a link
back to issue #1151 helps keep the data points connected.
