# iOS 27 / A13 Research

Status: research-only branch; no exploit implementation changes.

## Target

- Device: iPhone 11
- Identifier: iPhone12,1
- SoC: Apple A13
- Board: n104ap
- OS: iOS 27.0.1 (`24A446`)
- Board: `N104AP` / `n104ap`
- Kernel: Darwin 27.0.0, XNU `13432.2.10~2`, `RELEASE_ARM64_T8030`

The goal is to investigate whether the public Dopamine architecture can be adapted to a future public iOS 27-compatible exploit chain for A13, while keeping the user's installed OS unchanged.

## Current findings

### Terminus

Terminus has been publicly described as a kernel read/write (KRW) primitive for iOS 27.0–27.2.1. Researcher @0xjohnny publicly stated that iOS 27.0.1 is supported. As of 2026-12-23, the research located an announcement and compatibility statements, but no public Terminus source repository or end-user installer suitable for integration. A separate project, Xplo8E/Liter8, documents a different `tfp0` implementation tested on this exact iPhone 11 build; it is not Terminus and is not a drop-in Dopamine provider. See [LITER8_TFP0_REFERENCE.md](LITER8_TFP0_REFERENCE.md).

Terminus should therefore be treated as an external, unavailable dependency. Do not invent an API or implement a placeholder that implies compatibility.

References:
- https://x.com/Revealer_us
- https://x.com/0xjohnny

### Momentarius

A detailed static review of the A13 implementation against the target XNU fingerprint is in [MOMENTARIUS_A13_XNU_13432_AUDIT.md](MOMENTARIUS_A13_XNU_13432_AUDIT.md). It records the code's graphics-memory, instruction-scan, page-table, timeout, and cleanup assumptions, and separates what the exact-build Liter8 kernelcache evidence does and does not establish.

Momentarius is an A12/A13 PPL/SPTM bypass, with a dedicated A13 implementation in the public repository. It is not a standalone jailbreak and does not independently provide the kernel primitives required by Dopamine's exploit flow.

References:
- https://github.com/staturnzz/momentarius
- https://github.com/staturnzz/momentarius/blob/main/src/momentarius_a13.c

### Slopamine

Slopamine has been described by its researchers as combining Terminus KRW with Momentarius for A12/A13. The public announcement described it as an internal testing build, with stability work and coordination with the Dopamine team ongoing. This is evidence of research progress, not evidence of a public, installable release or a verified test on this exact device/build.

References:
- https://x.com/Revealer_us
- https://x.com/0xjohnny

### Dopamine baseline

This repository is based on Dopamine's 3.x line. The current public compatibility metadata and implementation must be treated as authoritative for what this code actually supports. Existing public support does not establish iOS 27.0.1 support.

Reference:
- https://github.com/opa334/Dopamine/tree/3.x

## Dopamine source audit

A source-level audit of the current Momentarius A13 integration, including the exact iOS version/build gate and primitive dependencies, is documented in [DOPAMINE_MOMENTARIUS_AUDIT.md](DOPAMINE_MOMENTARIUS_AUDIT.md). The current `3.x` metadata ends at iOS 26.0.1; do not widen it without validating the exact iOS 27.0.1 build and the required KRW provider.

## Research principles

1. Keep the target device on iOS 27.0.1. Do not recommend updating or restoring as a troubleshooting shortcut.
2. Do not add unverified exploit code or device-mutating operations.
3. Keep this work isolated on `ios27-a13-research`; do not alter the `3.x` baseline.
4. Distinguish public source support, researcher claims, internal testing, and independently verified results.
5. Any future device testing must include explicit recovery planning and a clear statement of risks before execution.

## Compatibility status

| Component | Role | Current assessment |
|---|---|---|
| Terminus | Kernel read/write | iOS 27.0.1 publicly claimed; implementation/API not publicly available in the reviewed sources |
| Momentarius | A12/A13 PPL/SPTM bypass | Public A13 source exists; integration depends on suitable kernel primitives |
| Slopamine | Combined research chain | Internal testing announcement; no public user release verified |
| Dopamine 3.x | Jailbreak framework | Useful architectural baseline; existing published compatibility does not include iOS 27.0.1 |
| Xplo8E/Liter8 `tfp0` reference | Alternate kernel read/write path | Exact `24A446` iPhone 11 runtime result documented, but tethered, macOS-dependent, and based on a custom-boot workflow; not a Terminus adapter |

## Immediate blockers

- Obtain and review a public Terminus implementation and license before designing an adapter.
- Determine the precise kernel primitive contract required by the current Dopamine exploit manager.
- Audit current Momentarius assumptions against the exact iOS 27.0.1 kernel and A13 platform.
- Establish a reproducible, non-destructive test plan before enabling any device-facing operation.
- Exact target identity is now confirmed: `iPhone12,1`, `n104ap`, iOS `27.0.1` build `24A446`, XNU `13432.2.10~2`, `RELEASE_ARM64_T8030`.
- Determine whether any public KRW provider can be integrated without the external Liter8 project's custom-boot, restore, and macOS requirements.

## Non-goals for this branch

- No signing, sideloading, installation, persistence, or jailbreak execution.
- No exploit implementation copied from private or unverified sources.
- No changes to the user's separate Liter8 Windows port.
