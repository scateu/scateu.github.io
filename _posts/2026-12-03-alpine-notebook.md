---
title:  "Alpine作为记事本"
layout: post
date: 2026-12-03
---

```
以下使用AI生成, 基于 https://github.com/scateu/alpine-patches/blob/master/0006-notebook/RELEASE.txt
```

# 给 Alpine 加上原生“笔记本”功能：基于 IMAP 的极简笔记与 Apple Notes 互通方案

我用终端邮件客户端 [Alpine](https://alpineapp.email/) 已经[整整十年](https://scateu.me/2015/08/23/alpine.html)了。每天打开电脑的第一件事，就是启动 Alpine。它内置的 IMAP 客户端极其稳健，是我用过最皮实、从不掉链子的同步工具。

过去几年里，我逐渐摸索出了一种新用法：**用 Alpine 写重要笔记，直接存入 IMAP 服务器，借此实现多台电脑之间的无缝同步。**

### 以前的土办法：用 Role（角色）模拟笔记

一开始，我通过 Alpine 自带的 Role（`#`）功能曲线救国：

1. 新建一个专门的 Role，不配置有效的 SMTP（随便填个占位地址），把 `Fcc`（发件备份目录）直接指向服务器上的 `Notebook/` 文件夹。
   * *注：为什么不叫 `Notes`？因为这个名字被苹果系统自带的备忘录（Notes.app）占用了。顺便一提，Apple Notes 默认也是直接拿 IMAP 当后端存储的，这个设计非常聪明。*
2. 每次想记东西，就按 `#` 选中这个角色，写完直接按 `Ctrl-X` “发送”——实际上邮件根本不会走 SMTP 发出去，而是直接通过 IMAP `APPEND` 存进 `Notebook/` 目录。

这套流程用来**新建笔记**非常顺手，唯一的痛点是**修改太麻烦**：想改旧笔记时，只能对着原笔记按回复（Reply），手动删掉每行开头的 `>` 引用符号，保存新版本后再回头把旧版本删掉。

### 现在的方案：直接给 Alpine 打补丁

为了彻底解决编辑痛点并打通苹果生态，我在 AI 的辅助下直接修改了 Alpine 的 C 源码，给它加上了原生的“笔记本”与 Apple Notes 兼容支持。

#### 1. 新增三项配置（Setup -> Config）

```text
Notebook Folder                   = Notebook
[X]  Alternate Notebook (=) Menu
[X]  Notebook Headers Compatible with Apple Notes
```

#### 2. 极简快捷键操作

* **全局新建（`=`）**：在任何可以使用 `#`（Role）的界面，直接按 `=` 就能新建一张空白笔记。写完按 `Ctrl-X` 直接保存到 `Notebook` 目录，不走任何发信流程。
* **快速跳转（`G` -> `=`）**：在按 `G`（Goto）打开文件夹的空输入框下，直接按 `=` 即可一键跳转到配置好的 `Notebook` 文件夹（无视当前默认显示的其他存储集合）。
* **菜单新建（`C` -> `B`）**：开启 `Alternate Compose Menu` 后，按 `C` 撰写邮件时会多出一个 `B New Note` 选项，效果和 `=` 一样。
* **原位编辑（`Ctrl-E`）**：进入配置好的 `Notebook` 文件夹后，在消息列表高亮某条笔记，或者按回车打开阅读界面后，直接按 `Ctrl-E` 即可进入编辑模式（没有任何多余的 `>` 引用符号）。按 `Ctrl-X` 保存新版本后，旧版本会自动标记为已删除（`\Deleted`），在执行 Expunge 清理前随时可以反悔恢复。

---

### 原理浅析：Apple Notes 是如何用 IMAP 存笔记的？

早期（非 iCloud 同步时期，以及如今第三方 IMAP 邮箱账号下的“备忘录”功能）的 Apple Notes 本质上就是把每条笔记当作一封标准的 RFC 822 邮件存放在 IMAP 服务器的 `Notes` 文件夹中，并通过三个自定义邮件头来识别笔记身份与版本演进：

1. **`X-Uniform-Type-Identifier: com.apple.mail-note`**：声明这封邮件是一条 Apple Notes 笔记，而非普通电子邮件。
2. **`X-Universally-Unique-Identifier`**：笔记的全局唯一标识符（UUID v4）。**这是实现“编辑更新”而非“新建副本”的核心**——当在 Alpine 中修改一条笔记并重新 `APPEND` 保存时，虽然生成了新的 `Date` 和 `Message-ID`，但只要保留原有的 UUID，Apple Notes 客户端就会将其识别为同一条笔记的最新修订版。
3. **`X-Mail-Created-Date`**：记录笔记的原始创建时间（若旧笔记缺失该字段，Alpine 会自动继承原邮件的 `Date` 头），确保编辑修改不会打乱笔记在列表中的原始创建时间戳。

在正文处理上，Apple Notes 通常将富文本保存为 HTML（有时带有 `multipart/alternative` 或 `multipart/related` 内嵌图片）。开启兼容模式后，Alpine 在打开编辑前会自动将 HTML 转为纯文本（优先提取纯文本分支，内嵌图片转为 `[Image removed]` 占位符，同时完整保留独立的文件附件），保存时写入纯净的纯文本与上述 Apple Notes 邮件头，从而实现终端与 iPhone/Mac 备忘录的双向读写互通。

---

### 演示录屏与相关仓库

* **终端录屏演示（asciinema）**：<https://asciinema.org/a/tbws7uFbgSqGFCcF>
* **本补丁源码与设计文档（GitHub）**：<https://github.com/scateu/alpine-patches/tree/master/0006-notebook>
* **个人 Alpine 补丁合集仓库**：<https://github.com/scateu/alpine-patches>

---

### 附：功能说明文档（内置 Help 译文）

#### 1. Notebook Folder（笔记本文件夹）

指定一个专用于存放笔记的邮箱文件夹。如果只填简单名称（如 `Notebook`），则会使用默认的存储集合（Save Collection）；你也可以填写本地绝对路径，或完整的 IMAP 路径（例如 `{imap.example.com:993/ssl/user=me@example.com}Notebook`）。留空则禁用笔记本功能。

* 开启 **Alternate Compose Menu** 后，按 `C` 再按 `B New Note` 可新建空白笔记。
* 开启 **Alternate Notebook (=) Menu** 后，在任何支持 `#`（Role）命令的界面直接按 `=` 即可新建空白笔记。
* **编辑现有笔记**：打开配置好的 Notebook 文件夹，在邮件列表中高亮笔记并按 `Ctrl-E`，或按 `Enter` 查看笔记后再按 `Ctrl-E`。支持纯文本（plain-text）消息以及首部分为纯文本的 `multipart/mixed` 消息。开启 **Notebook Headers Compatible with Apple Notes** 后，可将 HTML 笔记作为纯文本编辑，并在保存时自动添加 Apple Notes 邮件头。
* 按 `Ctrl-X` 会直接将笔记保存到 Notebook 文件夹，绝不会向外发送邮件。编辑保存后，旧版本会被标记为已删除（`\Deleted`）但不会立即彻底清除（Expunge），在手动清理文件夹前仍可取消删除；如果取消编辑或保存失败，原笔记会保持原样不受影响。

#### 2. Alternate Notebook (=) Menu（快捷笔记本菜单）

启用后，在任何可以通过 `#` 发起角色撰写的界面，直接按 `=` 即可新建空白笔记。此快捷键需要配合配置好的 **Notebook Folder** 使用，但**不依赖** Alternate Compose Menu。如需编辑旧笔记，只需在对应文件夹的列表或阅读视图中按 `Ctrl-E` 即可。

#### 3. Notebook Headers Compatible with Apple Notes（兼容 Apple Notes 的笔记本邮件头）

配合后端为 IMAP Notes 邮箱的 **Notebook Folder** 使用。保存时，Alpine 会自动写入 Apple 邮件笔记类型头、笔记 UUID 以及创建日期；编辑现有笔记时会保留原有的 UUID 和创建日期（如果存在）。此功能基于标准 IMAP 协议，不使用 iCloud Notes 同步。

编辑 HTML 笔记时，正文会被转换为纯文本；保存时仅存储纯文本，因此不会保留富文本格式和内联排版。内联图片会被丢弃并替换为 `[Image removed]`，独立附件则会予以保留。打开或取消编辑不会替换原笔记。此设置不会影响常规电子邮件的收发。

---

欢迎大家试用，有任何建议或想法欢迎交流！

