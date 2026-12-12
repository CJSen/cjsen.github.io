---
title: "用 PyInstaller 打包 WebSSH：给 IPv6-only 和小众架构服务器用"
date: 2024-12-07T00:00:00+08:00
draft: false
summary: "为 IPv6-only 和小众架构的云服务器打包 WebSSH 可执行文件，解决冷门系统无法直接安装的问题。"
tags:
  - "useful"
  - "selfmade"
toc: true
---

白嫖了几台小云服务器，但是苦于有些是 ipv6-only，有些国内难连接，所以在机器上部署了 webssh 以供使用。
但是几台小服务器的架构都比较少见，尤其是 serv00，使用 freebsd，大部分工具不提供相关可执行文件下载直接使用。
所以自己配置环境打包了一份，保存在 github 上。`https://github.com/CJSen/cm-webssh/releases/tag/v1.0.0`
感谢项目原作者：排名不分先后。

1. [cmliu](https://github.com/cmliu/webssh)
2. [crazypeace](https://github.com/crazypeace/huashengdun-webssh)
3. [huashengdun](https://github.com/huashengdun/webssh)

<img width="1181" alt="Image" src="https://github.com/user-attachments/assets/7ee6fff6-2a6a-415e-8036-3a685d525de6" />

<img width="1035" alt="Image" src="https://github.com/user-attachments/assets/a7ac349d-d2d0-44c5-8f97-20e50abd0710" />
