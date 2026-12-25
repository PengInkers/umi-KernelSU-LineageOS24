# umi-KernelSU-LineageOS24

构建基于 LineageOS 24（Android 17）的小米 10（umi）内核。

本仓库支持两种 KernelSU 方案，分别通过不同的 GitHub Actions 工作流构建：

| 工作流 | KernelSU 版本 | 集成方式 | 说明 |
| --- | --- | --- | --- |
| `构建基于LineageOS24的umi内核-含有KernelSU.yml` | **KernelSU v0.9.5**（官方最后一版支持非 GKI 的版本） | 官方 non-GKI 文档手动 hook | 含 SUSFS v1.5.5；管理器需使用官方 KernelSU v0.9.5 Manager APK |
| `构建基于LineageOS24的umi内核-含有KernelSU-Next.yml` | **KernelSU-Next legacy**（分支最新 HEAD，UAPI 7） | KernelSU-Next non-GKI 文档手动 hook | 不含 SUSFS；管理器需使用 KernelSU-Next 官方 nightly 管理器（UAPI 7，如 v3.4.2-413-g32cfed95） |

**KernelSU-Next官方Nightly构建管理器：https://nightly.link/KernelSU-Next/KernelSU-Next/workflows/build-manager-ci/dev/manager**

## 使用方式

在 GitHub Actions 中手动触发（workflow_dispatch）对应的工作流，构建完成后下载 Artifacts 中的 AnyKernel 刷机包，在解锁 Bootloader 的小米10（代号umi）设备上刷入。
