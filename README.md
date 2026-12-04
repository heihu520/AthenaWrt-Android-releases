# AthenaWrt Android APK Releases

公开 APK 分发仓库：仅存放发布说明、APK 和 SHA-256 校验文件；应用源码在独立私有仓库维护。

## 下载与更新

- 正式版：[Latest Release](https://github.com/heihu520/AthenaWrt-Android-releases/releases/latest)
- 新版 App：设置 → 检查应用更新。
- 旧版 0.1.0 使用旧更新地址，需要从这里手动下载新版 APK 并覆盖安装一次；不要先卸载。
- Android 会要求允许此来源安装应用，并由系统验证签名。

## 签名与验证

为兼容已有安装，当前 APK 使用与原本机安装包相同的证书（历史 Android Debug 证书），但正式包为非 debuggable Release 构建。后续更新必须保持签名连续性。此仓库不包含签名私钥、账号密码或 GitHub token。每次发布同时提供 APK SHA-256。

本地单测/静态检查通过不等于手机真机流畅度、切网恢复或安装闭环验收；请查看每个 Release 的验证范围。
