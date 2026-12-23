# Exact-build tfp0 reference: iPhone 11 / iOS 27.0.1

Status: external research reference only. No code copied and no device workflow authorized.

## Reported exact target result

The public Xplo8E/Liter8 run report identifies:

- Device: iPhone 11 (`iPhone12,1`, `n104ap`)
- OS: iOS 27.0.1 (`24A446`)
- Kernel: XNU `13432.2.10~2`, arm64e, `RELEASE_ARM64_T8030`
- Reported result: `task_for_pid(0)` succeeds and live kernel reads are confirmed.

This is a materially stronger exact-build KRW reference than a general firmware-range announcement. It is a separate `tfp0` implementation, not Terminus.

## Important limitations

The report is part of Xplo8E/Liter8's custom-boot workflow. Its README describes the project as:

- Tethered: the device must be booted through its pwn-DFU workflow.
- macOS 14+ and Xcode command-line tools are required.
- The full setup includes a custom-firmware erase restore, which wipes the phone.
- The `--tfp0` option is an optional kernel patch in the custom boot artifact.

Those requirements conflict with this research target's constraints: Windows host, no RP2350, and preserving the currently installed iOS environment. Do not recommend following that workflow on the target device.

The report also explicitly says writes to SPTM-protected memory were not established. Therefore it does not replace the need to validate Momentarius or another SPTM/PPL bypass.

## What this changes

- Exact-build kernel read access has been reported by a separate project on the same model/build/kernel.
- It does not provide a public Terminus API or prove Terminus can be integrated into Dopamine.
- It does not prove Momentarius is compatible with XNU `13432.2.10~2`.
- It does not make the external custom-boot workflow suitable for this user or device.

## References

- [Exact-build run report](https://github.com/Xplo8E/Liter8/blob/main/docs/runs/IOS_27_24A446_TFP0.md)
- [Xplo8E/Liter8 README](https://github.com/Xplo8E/Liter8)
- [Dopamine 3.x Momentarius metadata](https://github.com/opa334/Dopamine/blob/3.x/Application/Dopamine/Exploits/momentarius/Info.plist)
