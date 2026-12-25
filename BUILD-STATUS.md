# Build and verification status

Date: 2026-12-26

## Verified results

The official Samsung SM-N950F Pie archive `SM-N950F_PP_Opensource.zip` was checked for archive integrity. The archive's SHA-256 is:

```
353bdb420399e8f809e4b5a6db5261a1d6f0bb204a28d801e855c1a0fd77087b
```

The original kernel and separately modified driver sources were built in an isolated Linux environment using the Samsung-supplied AArch64 compiler and the `exynos8895-greatlte_defconfig` configuration. Both driver object builds completed successfully. The stock kernel subsequently completed the full `Image` target, including Samsung RKP and FIPS processing. SELinux, RKP and FIPS remained enabled.

The resulting original ARM64 Linux Image was approximately 31 MiB. The SHA-256 of that particular baseline output (not a published or flashable artifact) was:

```
809252c0b6e8d923bfe00a8b7d6256d01b57ab867aa73a1842eb7ccea0f2af4a
```

The original kernel image's embedded configuration was extracted and compared with the target device's running configuration: 4,505 entries matched and zero differed.

## Limits

The modified driver passed compilation only. Full modified-kernel build, boot image packaging, device deployment, RF reception, channel handling, and transmit support were not validated. The receive-only prototype must not be called a working monitor/injection solution. A matching configuration does not prove that two kernels are interchangeable. The stock kernel output has no Samsung build suffix and the exact vendor source revision was not established. No device was flashed.

Only source patches and sanitized build notes are provided. The original Samsung source remains subject to its upstream license.
