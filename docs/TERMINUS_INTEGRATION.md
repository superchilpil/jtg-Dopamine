# Terminus Integration Notes

Status: design investigation only. No adapter is implemented.

## Known role

Terminus has been publicly characterized as a kernel read/write (KRW) primitive for supported iOS 27 releases. Public statements include iOS 27.0.1 support. The implementation and a stable public API were not available in the sources reviewed for this branch as of 2026-12-23.

A compatibility claim is not an integration contract. This document deliberately does not invent function names, structures, offsets, entitlements, or initialization steps.

## Required information before integration

A proper integration review needs:

- Public source or an official binary distribution with a clear license and provenance.
- Supported device identifiers and exact build identifiers.
- Kernel-version constraints and any required boot or runtime state.
- The documented KRW interface: read/write semantics, address-space assumptions, error handling, and lifetime.
- Initialization and teardown requirements.
- Thread-safety and concurrency guarantees.
- Failure behavior and whether failures can leave the device in an unsafe state.
- A test harness that can validate primitive behavior without modifying persistent device state.

## Adapter boundary to investigate

Dopamine's exploit manager should remain the owner of exploit selection and lifecycle. If a public Terminus interface becomes available, evaluate a narrow adapter that:

1. Checks exact hardware and OS build eligibility.
2. Initializes the primitive using the documented public API.
3. Exposes only the kernel read/write operations required by downstream components.
4. Reports initialization and I/O failures explicitly.
5. Provides deterministic teardown where the primitive supports it.

Do not implement these steps until the upstream interface and behavior can be inspected.

## Interaction with Momentarius

Momentarius is not interchangeable with KRW. The research model under investigation is that KRW supplies the kernel memory primitives used by the broader jailbreak flow, while Momentarius supplies an A12/A13 PPL/SPTM bypass. Their responsibilities and required ordering must be verified against released source, not inferred from announcements.

## Distinguish Terminus from the separate tfp0 reference

A public Xplo8E/Liter8 report documents a separate `tfp0` kernel read/write path on an iPhone 11 running the exact target build `24A446` and XNU `13432.2.10~2`. This is not evidence that Terminus source or its API is available. The reported path is integrated into a custom-boot workflow and is not a drop-in runtime provider for Dopamine. See [LITER8_TFP0_REFERENCE.md](LITER8_TFP0_REFERENCE.md).

## Blocker

No Terminus adapter can be responsibly written from announcement-level information alone. Keep this file as a checklist until an official implementation or API specification is available.

## References

- https://x.com/Revealer_us
- https://x.com/0xjohnny
- https://github.com/opa334/Dopamine/tree/3.x
