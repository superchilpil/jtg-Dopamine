# Momentarius: iOS 27 Compatibility Audit

Status: preliminary source-level research; no compatibility claim for iOS 27.0.1.

## Upstream project

Momentarius describes itself as an A12/A13 PPL bypass. Its public repository includes a dedicated A13 source file:

- https://github.com/staturnzz/momentarius
- https://github.com/staturnzz/momentarius/blob/main/src/momentarius_a13.c

The presence of an A13 implementation establishes that the project contains an A13-specific code path. It does not establish compatibility with every iOS release on A13.

## Relationship to Dopamine

The Dopamine 3.x codebase integrates Momentarius as part of its exploit architecture. Momentarius is not a complete jailbreak by itself and should not be treated as providing all required kernel primitives. The existing integration is a useful architectural reference, but its declared OS/build eligibility must be checked rather than assumed to extend to iOS 27.

Baseline:
- https://github.com/opa334/Dopamine/tree/3.x

## iOS 27 questions to resolve

- Which exact iOS 27.0.1 kernel structures, symbols, and invariants are assumed by the A13 implementation?
- Are the relevant PPL/SPTM interfaces materially different from the last supported public Dopamine builds?
- Does the implementation depend on offsets or constants that are build-specific?
- What primitives must be provided before Momentarius is invoked?
- What does successful initialization guarantee, and what failure modes are possible?
- Has the exact iPhone12,1 / n104ap / iOS 27.0.1 combination been tested by the upstream authors?

No answer should be inferred from broad A12/A13 compatibility statements.

## Required audit before enabling

1. Diff the current Dopamine Momentarius integration against upstream Momentarius.
2. Map every compile-time and runtime platform/build gate.
3. Identify all hard-coded offsets, structure assumptions, and symbol-resolution dependencies.
4. Verify prerequisites from the public KRW provider implementation.
5. Build a test matrix with exact device, board, OS build, and kernel version.
6. Keep all device-mutating paths disabled until source review and non-destructive validation are complete.

## Exact XNU 27.0.1 source audit

A static review of the upstream A13 implementation against the target's XNU fingerprint is documented in [MOMENTARIUS_A13_XNU_13432_AUDIT.md](MOMENTARIUS_A13_XNU_13432_AUDIT.md). It identifies fixed graphics-memory and virtual-address assumptions, non-unique instruction-word scanning, page-table format assumptions, an unbounded worker wait, and cleanup/allocation questions. These are review findings, not proof that the code fails on the target; the exact graphics artifact and runtime assumptions remain unverified.

## Current conclusion

Momentarius is a relevant A13 component for the research effort, but the reviewed public evidence does not prove it is compatible with iOS 27.0.1 on this exact device. Slopamine's announcement indicates an A12/A13 combined research effort, but an internal testing announcement is not a public compatibility guarantee.

References:
- https://github.com/staturnzz/momentarius
- https://github.com/staturnzz/momentarius/blob/main/src/momentarius_a13.c
- https://github.com/opa334/Dopamine/tree/3.x
- https://x.com/Revealer_us
- https://x.com/0xjohnny
