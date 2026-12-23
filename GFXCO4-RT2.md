# gfxco4 rt2

This release preserves the RT2 module source used on the ASUS ROG Flow Z13
GZ302EA with Ryzen AI Max+ 395 / Radeon 8060S. It is based on
[amkillam/ryzen_smu d298366](https://github.com/amkillam/ryzen_smu/commit/d2983668300dd2a598e5a7dc40e71ce0678cc270).
The inherited GPL-2.0 license and copyright notices apply.

## Build

Use matching headers and the toolchain that built the running kernel.
On the tested Clang-built CachyOS kernel, run:

```sh
make LLVM=1
modinfo -F version ./ryzen_smu.ko
```

Expected module version is `0.1.7-gfxco4-trace-retry500-rt2`.
Hardware validation used Linux `7.4.0-rc7-1-cachyos-rc`. The module name
is `ryzen_smu`. Keep only one RSMU snapshot driver active when testing.
The inherited command and tuning interfaces are intended for deliberate use.

## Snapshot interface

The 3664-byte legacy sysfs view is retained. On the validated Strix Halo
PM Table version `0x64020C`, `/dev/ryzen_smu_pm_snapshot` exposes a private
4136-byte copy per open. The node is read-only with mode 0400. Opening it
refreshes the table through the driver. The module includes delayed startup
probing, firmware return-status logging and bounded transfer retries.

The [telemetry collector](https://github.com/maple-quartz18/radeon-8060s-telemetry/tree/main/pm_table)
can read the snapshot. The Z13 live comparison verified the full length and
data beyond the 4096-byte boundary. PRO 495 RT2 support remains unverified.
[Hardware validation](https://github.com/maple-quartz18/radeon-8060s-telemetry/issues/2#issuecomment-7940079887).
