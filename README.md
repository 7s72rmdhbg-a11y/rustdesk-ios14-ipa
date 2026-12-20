# RustDesk iOS 14.4 未签名 IPA 自动构建

本仓库只做一件事：用 GitHub Actions 从 RustDesk 官方 1.5.0 源码构建**未签名 IPA**，供 iOS 14.4 越狱设备安装。

## 为什么是 1.5.0

RustDesk 1.5.5 及 master 的 iOS 部署目标已提升到 iOS 15.0；1.5.0 仍为 iOS 13.0，兼容 iOS 14.4。

## 获取 IPA

1. 打开本仓库 **Actions** 页面。
2. 进入最新一次 **Build RustDesk 1.5.0 unsigned IPA for iOS 14.4** 运行。
3. 下载 Artifact `rustdesk-1.5.0-ios14-unsigned-ipa`，解压得到 `.ipa`。
4. 若需重新构建，进入该工作流点击 **Run workflow**；或修改 `.github/workflows/build-ios-ipa.yml` 后推送，会自动触发。

## iPhone 安装

越狱 iOS 14.4 需先安装 **AppSync Unified**，再用 **Filza** 打开 IPA 安装。

## 电脑端

直接下载 RustDesk 1.5.0 Windows 安装包：
https://github.com/rustdesk/rustdesk/releases/tag/1.5.0

自建中继服务器（可选）：
https://github.com/rustdesk/rustdesk-server
