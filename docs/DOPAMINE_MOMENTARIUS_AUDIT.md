# Dopamine / Momentarius A13 Integration Audit

Audit baseline: `3.x` branch, inspected 2026-12-23.
Research branch: `ios27-a13-research`.
Scope: source and compatibility metadata review only. No exploit code or support gates were changed.

## Executive result

The existing Dopamine tree already contains and builds an A13-specific Momentarius implementation. The blocker for iOS 27.0.1 is not a missing A13 code path: it is the current compatibility metadata, plus the absence of a verified iOS 27-compatible KRW provider and validation of Momentarius' assumptions on that OS build.

**The current Momentarius entry is explicitly unavailable to iOS 27.0.1 under the shipped support gate.** Its declared version range ends at 26.0.1. The metadata also contains a small exact-build inclusion list, but it does not include a known iOS 27.0.1 build. Do not simply extend the version range: that would make the exploit selectable, not prove it safe or functional.

## 1. Compatibility gate: exact source behavior

Files:
- [Momentarius Info.plist](../Application/Dopamine/Exploits/momentarius/Info.plist)
- [DOExploit.m](../Application/Dopamine/Jailbreak/DOExploit.m)
- [DOExploitManager.m](../Application/Dopamine/Jailbreak/DOExploitManager.m)

The Momentarius flavor declares:

- `DPExploitType = PPL`
- `DPSupportedDevices = A12, A13`
- `DPSupportedRanges = 15.0 through 26.0.1` (inclusive)
- `DPSupportInclude` exact build exceptions: `23B5044l`, `23B5059e`, and `23B5064e`

In `DOExploit.isSupported`, Dopamine:
1. Reads the hardware machine identifier with `uname`.
2. Reads `hw.cpufamily` and maps `CPUFAMILY_ARM_LIGHTNING_THUNDER` to `A13`.
3. Reads `kern.osversion` for the exact build identifier.
4. Checks the iOS version against the declared inclusive range.
5. Checks the supported device/CPU family.
6. Applies the include/exclude build rules.

Important detail: when the version range rejects a release, the manager consults `DPSupportInclude`. The listed build IDs can flip the result back to supported, but only on an exact match. A 27.0.1 device whose build is not one of those three remains unsupported.

The target is reported as iOS 27.0.1. Its exact build string has not been independently captured in this audit, so the device's build-specific outcome should be confirmed from the device before any future matrix entry. Regardless, the current range does not include 27.0.1 and the three listed build exceptions are the only visible override.

## 2. A13 hardware selection

File:
- [momentarius.c](../Application/Dopamine/Exploits/momentarius/momentarius.c)

The runtime implementation reads `hw.cpufamily` and selects `momentarius_init_A13()` for `CPUFAMILY_ARM_LIGHTNING_THUNDER`. The manager's CPU-family mapping uses the same family to identify A13.

This is family-level selection, not a dedicated iPhone12,1 / n104ap check inside Momentarius. The metadata accepts A13 generally. Therefore:
- The iPhone 11's A13 family matches the declared hardware family.
- This alone does not establish exact model, board, firmware, or kernel compatibility.
- The current OS version gate still excludes iOS 27.0.1.

## 3. Primitive dependency and exploit-manager flow

Files:
- [momentarius.c](../Application/Dopamine/Exploits/momentarius/momentarius.c)
- [momentarius.h](../Application/Dopamine/Exploits/momentarius/momentarius.h)
- [DOExploit.m](../Application/Dopamine/Jailbreak/DOExploit.m)
- [DOExploitManager.m](../Application/Dopamine/Jailbreak/DOExploitManager.m)

Momentarius is loaded as a PPL exploit framework. Dopamine scans the app's `Frameworks` directory, reads each framework's `Info.plist`, registers exploit flavors, filters them through `isSupported`, and dynamically loads the selected framework. It resolves and calls the exported `exploit_init` and `exploit_deinit` functions.

The Momentarius initializer immediately consumes existing libjailbreak kernel primitives, including kernel reads/writes, process/task lookup, virtual-to-physical translation, and kernel allocation helpers. It also reads the current primitive state and, after successful A13 initialization, installs its callback into `gPrimitives.physwritebuf`.

That establishes the dependency direction:

- A KRW-capable provider must already have initialized the primitives Momentarius uses.
- Momentarius then contributes its physical-write/PPL-bypass capability.
- Momentarius is not a substitute for Terminus or another KRW provider.

The source does not define a Terminus adapter or any Terminus API. Any future adapter must be based on an actual public Terminus implementation and the real libjailbreak primitive contract.

## 4. A13 source comparison with upstream Momentarius

Compared:
- Dopamine: `Application/Dopamine/Exploits/momentarius/momentarius_a13.c`
- Upstream: `staturnzz/momentarius/src/momentarius_a13.c`

The two A13 source files are effectively identical in the reviewed revision, apart from Dopamine's additional include of `<libjailbreak/primitives.h>`. This is strong evidence that Dopamine carries the upstream A13 implementation with a small integration-specific include change; it is not evidence that the upstream code has been validated on iOS 27.0.1.

Upstream project description:
- https://github.com/staturnzz/momentarius

## 5. A13 implementation assumptions that need validation

The A13 path is not a table of per-iOS offsets. It performs runtime discovery by scanning mapped graphics/kernel-related memory for marker data and instruction patterns. However, it still contains important platform and layout assumptions, including:

- A fixed A13 graphics-related physical address used during initialization.
- A fixed A13 kernel text virtual-address base.
- A marker signature and expected layout for metadata found in the mapped text region.
- Assumptions about page-table levels, descriptor formats, physical-address masks, and kernel virtual-address layout.
- Instruction-pattern discovery for the relevant TTBR1 load and hook location.
- Graphics/framebuffer and IOMobileFramebuffer behavior used by the patching path.

Runtime scanning reduces dependence on a single hard-coded instruction offset; it does not guarantee that the expected signatures, surrounding instructions, physical layout, or graphics behavior remain valid on a later OS release.

The implementation also uses a worker thread that waits for a kernel mapping/PTE condition and then coordinates a graphics write loop. The reviewed wait path has no obvious bounded timeout. A failed assumption could therefore cause a hang or leave initialization incomplete rather than producing a clean, immediate unsupported result. This needs a dedicated failure-path review before any device test.

## 6. What can be concluded for iPhone 11 / iOS 27.0.1

| Check | Result | Confidence |
|---|---|---|
| A13 family recognized by Dopamine | Yes | Direct source evidence |
| Momentarius declares A13 support | Yes | Direct plist evidence |
| A13 implementation is present and included in project | Yes | Source and Xcode project evidence |
| Current Momentarius support range includes 27.0.1 | No | Direct plist and gate logic |
| Exact iPhone12,1 / n104ap special-case support | Not present in the reviewed Momentarius gate | Direct source evidence |
| Momentarius has its required KRW primitives by itself | No | Direct source dependency evidence |
| A13 code is proven compatible with iOS 27.0.1 | Not established | No device/build validation |
| Terminus can currently be integrated from public source | Not established | No public API/source reviewed |

## 7. Recommended next research tasks

1. Capture the exact product type, board ID, iOS build string, and kernel version from the target without changing its OS.
2. Obtain a public Terminus source release or API specification and document its license/provenance.
3. Map Terminus' actual read/write interface to the libjailbreak primitive contract; do not create a speculative shim.
4. Review the full Momentarius A13 init/deinit lifecycle, including allocation cleanup, worker-thread termination, and failure cases.
5. Build a compatibility matrix by exact iOS build and hardware identifier, with upstream-confirmed or independently reproducible evidence.
6. Only after those items, consider a separately reviewed compatibility change. Never widen the plist range as a stand-in for validation.

## 8. Exact-build KRW evidence from a separate project

A public Xplo8E/Liter8 device-run report identifies the same target combination: iPhone 11 (`iPhone12,1`, `n104ap`), iOS `27.0.1` build `24A446`, XNU `13432.2.10~2`, `RELEASE_ARM64_T8030`. It reports a working `task_for_pid(0)` port and live kernel reads on that build. This establishes that a separate custom-boot `tfp0` route has been demonstrated on the exact target; it does not establish that Terminus is available, that the existing Dopamine primitive interface can consume it, or that Momentarius works against iOS 27.0.1.

The same project's README describes its workflow as tethered and macOS-dependent, with pwn-DFU booting and an erase-restore step for its full setup. It is therefore not a practical route under the current constraints (Windows-only host, no RP2350, preserve the installed OS). It is useful as a technical reference only. The report explicitly leaves SPTM-protected writes unestablished.

Reference: [Xplo8E/Liter8 exact-build tfp0 run](https://github.com/Xplo8E/Liter8/blob/main/docs/runs/IOS_27_24A446_TFP0.md); [project README and workflow requirements](https://github.com/Xplo8E/Liter8).

## Safety boundary

This branch remains documentation-only. Do not change `DPSupportedRanges`, add iOS 27 build exceptions, compile a modified exploit for device use, or run it on the target as part of this audit. Such changes would bypass the current safety gate without establishing compatibility.
