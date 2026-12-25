# 思想 Sixiang

一个离线可用的哲学与心理学阅读应用。142 条主题条目，另有应用专题、深度沟通、人格实验、相关领域与书架；支持搜索、分类、收藏、字号调节与拼音字体设置。

## 在线使用

启用 GitHub Pages 后访问：<https://rugfyy.github.io/sixiang/>

## 各平台用法

| 平台 | 用法 |
|---|---|
| Windows | 用 Edge/Chrome 打开在线地址，地址栏点「安装应用」；或下载源码后双击 `index.html` |
| macOS（苹果电脑） | 用 Safari/Chrome 打开在线地址；Safari 菜单「文件 → 添加到程序坞」，Chrome 点「安装」；或双击 `index.html` |
| iPhone / iPad | Safari 打开在线地址，点分享按钮 →「添加到主屏幕」，即可像 App 一样全屏使用、离线打开 |
| Android（安卓） | Chrome 打开在线地址 →「添加到主屏幕/安装应用」；或下载 `思想.html` 用浏览器打开；另有安卓 APK 工程（WebView 离线壳，见下） |

> 说明：本项目是 PWA（渐进式网页应用），不是 App Store / Microsoft Store 原生上架包。iOS 原生上架需要 Apple 开发者账号（99 美元/年）与 Xcode 打包，本仓库未包含 iOS 原生工程；PWA 已覆盖安卓、Windows、苹果手机、苹果电脑四端日常使用。

## 安卓 APK

安卓另有 WebView 离线壳工程，包名 `com.quanquan.zuopinzidian`，应用名「思想」，把单文件 HTML 内嵌打包、离线可用。构建方式：用 Android SDK 的 `aapt2`/`d8`/`apksigner` 把 `index.html` 放入 assets 后打包签名（自签证书需自行保管，换证书会导致无法覆盖升级）。APK 二进制不入本仓库（GitHub 仓库只放源码），需要时按上述方式本地构建，或在 Releases 发布。

## 本地运行

```bash
git clone https://github.com/rugfyy/sixiang.git
cd sixiang
# 任选其一
python3 -m http.server 8000   # 然后打开 http://localhost:8000
# 或直接双击 index.html（离线缓存需 http(s) 环境）
```

## 结构

```
index.html              应用本体（单文件，含全部内容与样式脚本）
manifest.webmanifest    PWA 清单
sw.js                   离线缓存 Service Worker
icon.svg                图标
LICENSE                 MIT 许可证
```

## 内容说明

条目标题与正文均为自有改写与提纯注释，不含第三方作者署名与外链跳转。人格实验为自测练习，非官方量表、非临床诊断。

## 许可证

[MIT](LICENSE)

## 本地打开（不用联网）

仓库里的 `思想.html` 是单文件版（与 `index.html` 内容相同），全部内容内嵌、无外链依赖：

- **Windows**：下载 `思想.html`，双击用 Edge/Chrome 打开；在线版可在地址栏「安装应用」装成桌面 PWA。
- **macOS（苹果电脑）**：下载 `思想.html`，双击用 Safari/Chrome 打开；在线版 Safari「文件 → 添加到程序坞」或 Chrome「安装」。
- **iPhone/iPad（苹果手机）**：把 `思想.html` 存到「文件」App，点开后用 Safari 打开；想要桌面图标和离线缓存，用在线版 Safari 分享 →「添加到主屏幕」。
- **Android（安卓）**：下载 `思想.html` 用 Chrome 打开；在线版 Chrome 菜单「添加到主屏幕/安装应用」装成 PWA；或安装安卓 APK（见上节）。

收藏等本地记录保存在浏览器本地存储，换浏览器/换设备不互通。
