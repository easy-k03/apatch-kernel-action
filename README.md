# OPPO SM8250 kernel build (Docker/LXC + KernelSU + APatch + AnyKernel3)

GitHub Actions workflow for [youngguo18/android_kernel_OPPO_sm8250](https://github.com/youngguo18/android_kernel_OPPO_sm8250) (`14.1`, Linux **4.19.321**, OPPO Reno6 Pro+ / kona).

This directory is a drop-in. Copy `.github/workflows/build-kernel.yml` and `kernel/configs/docker-lxc.config` into a fork of that kernel tree (the fragment must live at `kernel/configs/` in the kernel source, which is where the workflow also writes it at build time).

## What it builds

- Defconfig: `vendor/sm8250_defconfig` (override in the workflow form).
- Toolchain: AOSP Clang (`clang-r450784d` by default), `LLVM=1`.
- Image: `arch/arm64/boot/Image` plus `dtbo.img` and concatenated `kona*.dtb`, matching this tree's `zip.sh`.
- Package: AnyKernel3 zip. Uses the in-tree `anykernel/` (including `tools/`) when it is complete, otherwise [osm0sis/AnyKernel3](https://github.com/osm0sis/AnyKernel3) with this tree's `anykernel.sh`.

## KernelSU

Non-GKI 4.19. Official KernelSU dropped non-GKI after v1.0, so:

| Variant | Default ref | Notes |
| --- | --- | --- |
| `kernelsu` | `v0.9.5` | Last official non-GKI release |
| `kernelsu-next` | `next` | 4.14–5.4 non-GKI branch. Do not use `dev` here |

Integration is the upstream `kernel/setup.sh` (symlink `drivers/kernelsu`, append Makefile/Kconfig). `CONFIG_KSU=y` and kprobes are set in the fragment. The stock defconfig forces `CONFIG_KPROBES=n`; the workflow strips those lines before merging so kprobe hooking can actually turn on. Manual syscall hooks are not applied — if kprobes bootloop on this SoC, switch the workflow to the manual-hook patches from the KernelSU non-GKI guide.

## APatch

APatch does not link into the kernel tree. It needs `CONFIG_KALLSYMS=y` and `CONFIG_KALLSYMS_ALL=y` (already set in `sm8250_defconfig`, reaffirmed by the fragment). After flashing, patch the boot image with the [APatch](https://github.com/bmax121/APatch) manager or `kptools`. Building KernelSU and APatch requirements together is fine; pick one root solution at flash/patch time.

## Docker / LXC configs

`kernel/configs/docker-lxc.config` turns on the symbols reported missing by `lxc-checkconfig` / Docker on this kernel, including:

- cgroup v2 controllers: cpu (`CFS_BANDWIDTH`), cpuset, io (`BLK_CGROUP` + `BLK_DEV_THROTTLING`), memory, pids, device, perf, hugetlb, net_cls, net_prio
- namespaces: pid, ipc, user, cgroup (net/uts already on) — also what Flatpak/bubblewrap needs, plus `DEVPTS_MULTIPLE_INSTANCES` and FUSE
- `CONFIG_DEVTMPFS`, `CONFIG_BTRFS_FS`, `CONFIG_KVM`, `CONFIG_NTFS_FS` / `CONFIG_NTFS_RW`
- bridge netfilter, ipvlan, macvlan, vxlan, IPv6 masquerade, nftables, IPVS, posix mqueue

ZFS is not in mainline 4.19. Enabling it means an out-of-tree OpenZFS module built against this exact tree; it is not part of this workflow.

`/proc/sys/kernel/keys/root_maxkeys` is a sysctl, not a Kconfig symbol. Set it from userspace (`sysctl kernel.keys.root_maxkeys=1000000`).

## Run

Actions → **Build OPPO SM8250 kernel** → Run workflow. Artifacts:

- `AnyKernel3-*.zip` — flash in recovery
- `kernel-image-*` — raw `Image` (for APatch/`kptools`) and the final `.config`
