# physlab-ios

电学实验台 iOS 壳：WKWebView 加载 `https://physics-lab-web-9jg.pages.dev/m.html`。

GitHub Actions 在 macOS runner 上用 `swiftc` 直接编译 arm64 二进制，手工组装 `Payload/App.app` 并 zip 成 IPA，产物发布到 Release。

安装方式：下载 Release 里的 `physlab.ipa` → 爱思助手「IPA 签名」→ 用 Apple ID 签名 → 安装到 iPhone。
