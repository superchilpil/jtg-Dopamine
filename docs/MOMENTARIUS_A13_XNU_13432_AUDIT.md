# Momentarius A13: XNU 13432.2.10~2 source audit

Status: static source audit only. No exploit code changed and no device execution performed.

## Exact target

- Device: iPhone 11, `iPhone12,1`
- Board: `n104ap` / IORegistry hardware model `N104AP`
- SoC/platform: A13 / `T8030`
- iOS: `27.0.1`, build `24A446`
- Kernel: Darwin `27.0.0`, XNU `13432.2.10~2`, `RELEASE_ARM64_T8030`

The XNU fingerprint is directly useful because Xplo8E/Liter8's profile registry groups builds `24A435`, `24A437`, and `24A446` under the same embedded XNU fingerprint. Its comments report that the executable kernel sections relevant to its own resolver plans remained byte-identical across those builds, and that 501 records from ten kernel plans matched. This is useful exact-build kernelcache evidence, but it is not a Momentarius test: Liter8's resolver plans and Momentarius's graphics-memory path are different code.

References:
- [Liter8 firmware profile registry](https://github.com/Xplo8E/Liter8/blob/main/Sources/Liter8Core/Profiles/FirmwareProfile.swift)
- [Liter8 exact-build tfp0 run](https://github.com/Xplo8E/Liter8/blob/main/docs/runs/IOS_27_24A446_TFP0.md)

## Source reviewed

Upstream Momentarius:
- [A13 implementation](https://github.com/staturnzz/momentarius/blob/main/src/momentarius_a13.c)
- [Shared implementation](https://github.com/staturnzz/momentarius/blob/main/src/momentarius.c)
- [Architecture and state definitions](https://github.com/staturnzz/momentarius/blob/main/include/momentarius.h)
- [Memory mapping and page-table helpers](https://github.com/staturnzz/momentarius/blob/main/src/utils.c)
- [Helper declarations](https://github.com/staturnzz/momentarius/blob/main/include/utils.h)

Dopamine's A13 integration was previously found to be effectively the upstream implementation with an integration-specific include. Its shipped Momentarius metadata still stops at iOS 26.0.1. No support gate should be widened based on this static review.

## Findings

### 1. Hardware and graphics-memory assumptions

The shared initializer uses a fixed physical address, `0x206050000`, to map the graphics IORVBAR register area and reads the graphics text physical base from it. The A13 initializer then maps the first 16 KB of that graphics text region.

The A13 path also hard-codes the graphics text virtual base as `0xFFFFFF8000000000`. It discovers the text/data boundary and related metadata by scanning for a marker value and interpreting fields at fixed offsets around that marker.

Implication: matching A13 / T8030 is necessary but insufficient. The exact board's graphics register mapping, graphics text physical base, marker presence, metadata layout, and virtual-address assumptions all need confirmation on the target. The kernel XNU fingerprint alone does not prove those graphics-side assumptions.

### 2. Instruction discovery is bounded but not robustly validated

The A13 path scans a 16 KB graphics-text window for instruction words associated with TTBR1 loading and the hook location. It supports two instruction-shape variants.

The scan is not a semantic disassembler or a unique-match resolver:
- The method-1 path selects the first `cmp x0, #0` followed by a conditional branch, then searches forward for the first `cmp x1, #0`.
- The method-2 path searches for individual instruction words such as `msr TTBR1_EL1`, `bfxil`, and `mrs SCTLR_EL1`, then infers offsets from their positions.
- The code checks that final offsets are nonzero, but does not prove that each instruction sequence is unique or that the surrounding control flow matches the expected function.

Implication: a successful scan is not by itself evidence that the intended hook site was identified. Exact-build graphics text must be inspected and the resolved locations checked against surrounding instructions and control flow.

### 3. Page-table format and address assumptions

The shared header and helper code encode assumptions about:
- 16 KB translation granules (`TT_L3_SHIFT = 14`);
- L1/L2 traversal spans and index widths;
- physical-address masks and descriptor bits;
- kernel virtual-address validity and the high-half mapping;
- page-table layout and translation behavior.

The A13 initializer additionally constructs replacement translation tables and derives target page-table entries using fixed masks and descriptor constants.

Implication: these assumptions need to be compared with the actual A13 page-table configuration and the exact kernel's memory-management implementation. The fact that XNU's build string matches does not validate the hardware page-table descriptors or the code's assumptions about all mapped regions.

### 4. Initialization can block indefinitely

After setting up the graphics write loop, the A13 initializer starts a worker thread that polls for a target PTE value. The graphics writer loops until that worker sets the global stop flag. The worker has no bounded overall timeout; it periodically suspends/resumes the framebuffer but continues polling until the condition is met.

If the expected PTE transition never occurs, the worker and caller can remain blocked in the write loop / thread join. This is a serious failure-path and device-stability concern. It must be understood before any device-facing test.

### 5. Cleanup and allocation lifecycle need a separate review

The initializer allocates several kernel pages and user buffers before all validation has completed. The deinitializer frees the user buffers and restores the target PTE if one has been established, but the visible code does not provide a complete ownership/release path for all kernel allocations created through the pipe-buffer allocator. This may be intentional for the exploit's lifecycle, but it needs explicit confirmation rather than being assumed safe.

The code also has early returns at many points in A13 initialization. They route through shared deinitialization only when called from the outer initializer; the correctness of every partially initialized state depends on the shared cleanup logic and the state fields being initialized consistently.

## Compatibility assessment

| Question | Assessment |
|---|---|
| Does target hardware match the A13 code path? | Yes, at CPU-family level |
| Does the target kernel fingerprint match the known XNU 27.0.1 family? | Yes, `xnu-13432.2.10~2/RELEASE_ARM64_T8030` |
| Does Liter8 provide exact-build kernelcache evidence? | Yes, for its own resolver plans and tfp0 workflow |
| Does that prove Momentarius's graphics assumptions? | No |
| Are the A13 instruction signatures verified against the target graphics text? | Not yet |
| Are page-table assumptions verified for this exact target? | Not yet |
| Is the worker failure path bounded? | No, not in the reviewed code |
| Is iOS 27.0.1 supported by Dopamine's shipped Momentarius gate? | No |
| Is it safe to add 27.0.1 to the support plist now? | No |

## What is needed to advance the audit

1. Obtain the exact `24A446` IPSW and extract its kernelcache for independent XNU/Mach-O inspection. Do not restore or modify the phone.
2. Identify the exact graphics/firmware artifacts relevant to the IORVBAR and graphics-text assumptions; the kernelcache alone cannot validate a physical graphics mapping.
3. Compare the target build's page-table configuration and XNU memory-management structures with the constants and traversal assumptions in Momentarius.
4. If the required graphics artifact cannot be obtained from the IPSW, collect non-destructive runtime observations from the already-booted target; do not invoke Momentarius to obtain them.
5. Review the worker-thread timeout, cancellation, cleanup, and kernel-allocation ownership before any device testing.
6. Only then decide whether a narrowly scoped compatibility change is justified.

## Safety boundary

This is a static audit. Do not run Momentarius on the phone, widen `DPSupportedRanges`, add build exceptions, or change exploit code as part of this research step. The exact-build tfp0 report is not a Momentarius compatibility result.
