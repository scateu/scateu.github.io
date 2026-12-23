---
title:  "Keynote Capture：把 Keynote 变成全局剪贴板和闪念收集箱"
layout: post
date: 2026-12-23
---
以下内容使用如下提示词生成:

> https://github.com/scateu/keynote-capture please write a chinese blog post, as the author. please see my tone at https://scateu.me

平时整理碎片信息、截图和代码片段，最怕“切来切去”。看到一段好文字或者终端输出，先切到目标软件、新建页面、粘贴、调格式，再切回来——这一套操作下来，原来的思路基本也就断了。

之前我折腾过用 Shortcuts 往纯文本 `inbox.txt` 里追加内容，也给 Alpine 打过补丁当 IMAP 笔记本。但有时候收集的素材不只是纯文本，还包含大量的截图、网页带格式摘录、甚至终端里带颜色的高亮输出。想来想去，macOS 自带的 Keynote 其实是个被低估的“视觉草稿本”：每一页都是独立的画布，图文混排极其自由，而且能导出成 PDF 或直接拿来演讲。

唯一的痛点是：往 Keynote 里塞东西不够快。

于是我写了一个极简的 macOS 菜单栏小工具：**Keynote Capture**。

### 它的核心逻辑

不驻留 Dock，只在菜单栏蹲着。核心原则就两条：

1. **绝不打断当前工作流**：按下全局快捷键，后台默默往正在打开的 Keynote 演示文稿末尾追加一页空白版式的幻灯片，焦点依然留在你当前的 App 里（当然，如果你想顺便切过去看一眼，也可以在菜单里打开“捕获后将 Keynote 置前”）。
2. **绝不污染剪贴板**：所有内容直接读取并注入，不会修改你剪贴板里的原始内容。

### 几种顺手的捕获姿势

* **剪贴板一键入库（`⌃⌥⌘V`）**：在任何地方复制了截图、Finder 里的图片文件、网页富文本或者纯文本，按一下快捷键直接变成新的一页。
  * **图片**：自动居中并按比例缩放铺满画布，不拉伸。
  * **网页富文本 / HTML**：保留文字颜色和加粗（比如网页标题），去掉乱七八糟的背景色和多余排版，统一转为可编辑的 Helvetica 文本框。
  * **纯文本**：自动转为 Menlo 等宽字体，段前距设为 0，遇到大段文字会自动缩小字号以尽量塞进一页。
* **终端代码高亮保留（`⌃⌥⇧⌘V`）**：在 Terminal.app 里直接复制带语法高亮的命令输出，用这个快捷键捕获，不仅能完整保留颜色和缩进，连终端的背景色都会原封不动地带进可编辑的 Menlo 文本框里。
* **全局 Quick Note 闪念框（`⌃⌥⌘Space`）**：脑子里突然蹦出个想法，不想先复制再粘贴？直接呼出悬浮输入框，敲完按 `⌘↩` 回车，窗口秒关，后台自动追加成一页新幻灯片。
* **固定目标文稿（Pin Destination）**：默认情况下内容会发往最前面的 Keynote 窗口。如果你同时开着好几个 PPT，可以在菜单栏里直接“钉住”某一个特定文稿，防止发串。
* **可选时间戳**：可以在菜单栏开启右下角时间戳（`YYYY-MM-DD HH:mm:ss`），方便日后回溯当时是什么时候顺手记下来的。

### 权限与安装

整个工具没有任何第三方依赖，用 Apple 自带的 Command Line Tools 就能直接编译（`make`）。权限方面也非常克制，只需要在首次运行时允许它通过 Automation 控制 Keynote 即可，**不需要**辅助功能（Accessibility）或屏幕录制权限。

如果直接从 GitHub Releases 下载编译好的通用包（Universal `.dmg`），由于没有花钱买 Apple Developer ID 签名公证，拖进 `Applications` 后如果被系统拦截，在终端里清一下隔离属性就能正常打开：

```bash
xattr -dr com.apple.quarantine "/Applications/Keynote Capture.app"
```

### 仓库地址

源码、构建说明和演示 GIF 都放在 GitHub 上了，欢迎自取或提建议：

* GitHub：`https://github.com/scateu/keynote-capture`
