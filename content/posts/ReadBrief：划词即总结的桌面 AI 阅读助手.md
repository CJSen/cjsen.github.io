---
title: "ReadBrief：划词即总结的桌面 AI 阅读助手"
date: 2026-08-14T02:27:00+08:00
draft: false
summary: "一个自己写的桌面小工具：在任意应用里选中一段文字，按一下快捷键，光标旁边直接出 AI 要点总结。"
tags:
  - "useful"
  - "selfmade"
toc: true
---

> 记录一个自己写的小工具：在任意应用里选中一段文字，按一下快捷键，光标旁边直接出要点总结。

## 为什么会做这个东西

读英文文档、长文章或者一大段聊天记录时，经常只想让 AI 帮我把其中一段概括一下。常规做法是复制文本，切到浏览器，粘贴，等回答，再切回来。次数一多，打断感很明显。

我想要的工作流更短：选中文字，按快捷键，总结出现在光标附近，视线不用离开当前窗口。全屏使用其他应用时也一样。

ReadBrief 就是按这个思路做的桌面工具，支持 macOS 和 Windows。

项目地址： [ReadBrief](https://github.com/CJSen/ReadBrief)

官网地址： [ReadBrief](https://readbrief.936668.xyz/)

## 它到底做了什么

核心流程只有三步：

1. 在任意应用中选中一段文字
2. 按 `⌘+Shift+Z`（Windows 是 `Ctrl+Shift+Z`）
3. 光标附近出现系统级浮窗，流式输出总结

浮窗是系统级窗口，会悬浮在当前应用之上，不会激活 ReadBrief 本身，也不会把桌面切出去。这一点对全屏场景很重要。

每次总结都会自动存进本地历史，之后可以搜索、打标签、收藏、复制或重新生成。

<img width="480" alt="总结浮窗" src="/images/readbrief/总结浮窗.png" />

主窗口是历史记录页，左边是列表，右边可以对照原文和总结。找旧内容时直接搜关键词就行。

<img width="600" alt="主界面历史记录" src="/images/readbrief/主界面.png" />

## 几个我觉得实用的细节

**多 AI 服务**：支持 OpenAI、Claude、Gemini 三种协议，可以配置多个服务，测速后设默认。切换服务不用改代码。

**密钥放在后端**：AI 请求由 Rust 后端发起，密钥只存在本地配置文件里，前端界面拿不到。这样 WebView 一侧即使被人盯上，也没有密钥可读。

**自定义提示词**：内置一套，也可以自己加。提示词里用 `{{text}}` 代表选中的文本，还能绑到不同快捷键上。翻译、解释代码、提取待办，都可以各配一个。

<img width="600" alt="提示词管理" src="/images/readbrief/提示词管理.png" />

**参数覆盖**：思考型模型会让划词总结明显变慢。ReadBrief 在服务级和快捷键级都留了 JSON 参数覆盖，发送时做深合并，同名参数以快捷键级为准。常见写法是 `{"enable_thinking": false}`，用来关掉模型思考。DeepSeek 协议的划词总结和翻译默认会自动关思考。

**外观**：亮暗主题、五档字体大小，界面支持中英双语，总结语言可以单独设置。

> 【截图占位】设置中心：AI 服务、快捷键、提示词、外观等标签页。请补充图片。

托盘里也能直接操作，读不到选中文本时可以用粘贴并总结。

<img width="360" alt="托盘菜单" src="/images/readbrief/托盘菜单.png" />

## 怎么用起来

系统要求：macOS 13.0 及以上，Windows 10 及以上。

macOS：

1. 下载 `ReadBrief.dmg`，挂载后把 App 拖进应用程序目录
2. 打开系统设置 → 隐私与安全性 → 辅助功能，给 ReadBrief 开启权限。这一步用于读取选中文本
3. 打开设置 → AI 服务，填入协议、API Key 和模型
4. 在任意应用里选中文字，按 `⌘+Shift+Z`

当前构建还没做 Apple 公证，首次打开可能提示无法验证开发者。可以右键点击 App 再选打开，或者执行 `xattr -cr /Applications/ReadBrief.app` 解除隔离标记。安装包打不开时，在系统设置的隐私与安全性页面底部点仍要打开，或用 `xattr -cr <dmg 路径>` 处理。

Windows：

1. 下载 `ReadBrief_x.y.z_x64-setup.exe`，运行安装向导
2. SmartScreen 拦截时点更多信息 → 仍要运行。当前版本尚未做代码签名，属于正常现象
3. 在设置 → AI 服务里添加服务和密钥
4. 选中文字后按 `Ctrl+Shift+Z`

常用快捷键：

| 操作      | 快捷键                      |
| ------- | ------------------------ |
| 呼出浮窗并总结 | `⌘ + Shift + Z`（可自定义）    |
| 复制总结    | `⌘ C`                    |
| 重新生成    | `⌘ R`                    |
| 固定浮窗    | `⌘ P`                    |
| 发送或总结   | `Enter`，`Shift+Enter` 换行 |
| 退出      | `Esc`                    |

Windows 上把 `⌘` 换成 `Ctrl` 即可。

## 想自己构建的话

```bash
npm install
npm run tauri dev
npm run tauri build
```

技术栈是 Tauri 2，前端 React + TypeScript + Vite，后端 Rust，负责 AI 流式请求、全局快捷键、划词捕获和 SQLite 存储。浮窗在 macOS 上用原生 NSPanel，Windows 上用原生窗口。

需要 Rust 工具链和 Node.js 22 及以上版本。macOS 还要装 Xcode Command Line Tools，Windows 需要 Visual Studio C++ 生成工具与 WebView2 运行时。

## 两个常见问题

**划词读不到文本怎么办？** 部分应用（例如 Safari）的辅助功能属性不完整，工具拿不到选中内容。可以改用托盘里的粘贴并总结，或者手动粘贴到浮窗后按 `Enter`。

**安全吗？** 密钥只写在本地配置文件，请求由后端发出，前端界面读不到密钥。总结历史存在本地 SQLite，不上传。

## 最后

这个工具解决的是一个很小的痛点：把选中的文字交给 AI，别打断我当前的事。做完之后我自己用得最多的其实是历史搜索，之前看过的结论能很快找回来。

项目基于 MIT 许可开源，欢迎去 [ReadBrief](https://github.com/CJSen/ReadBrief) 看看。如果觉得有用，麻烦点个 star。
