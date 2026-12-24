# 幕间 · MUJIAN 跨端安装包与自动升级分发仓

本仓库是 **幕间（MUJIAN）** 官方跨端客户端安装包与 Ed25519 签名升级清单的公开分发仓库（不包含应用源码）。

## 安装包下载

请前往本仓库 [**Releases 页面**](https://github.com/zzliu-coder/mujian-releases/releases) 下载对应平台最新安装包：

- **Windows**：`.exe` 安装程序（NSIS，支持应用内签名自动升级）
- **macOS**：`.dmg` 磁盘映像（Apple Silicon / Intel）
- **Android**：`.apk` 安装包（支持国内网络应用内直连升级检查）

## 自动升级清单通道（`manifest` 分支）

客户端内置公钥会自动校验以下升级清单中的签名后执行更新：

- 国内加速通道（jsDelivr CDN）：`https://fastly.jsdelivr.net/gh/zzliu-coder/mujian-releases@manifest/latest-cn.json`
- GitHub 直连通道：`https://github.com/zzliu-coder/mujian-releases/releases/latest/download/latest.json`
