---
title: "notify-hub：一个 HTTP 接口把通知发到所有渠道"
date: 2026-11-26T02:27:00+08:00
draft: false
summary: "一个自托管通知网关：通过一个 HTTP 接口，把消息同时发到 QQ、Telegram、钉钉、飞书、Discord、Slack 和邮箱。"
tags:
  - "useful"
  - "selfmade"
toc: true
---

> 记录一个自托管通知网关：一个 HTTP 接口，把消息同时发到 QQ、Telegram、钉钉、飞书、Discord、Slack 和邮箱。

## 为什么又写了个通知工具

我之前的项目里，通知功能基本都是临时写的。CI 构建失败发一条 Telegram，机器人状态异常发一条 QQ，重要提醒再发封邮件。每接一个渠道就复制一段代码，凭据散落在各个项目的环境变量里，改一次配置要翻好几个仓库。

这类需求其实很统一：把一段文字从一个地方送出去，送到多个地方。真正麻烦的是渠道对接和后续维护。所以就有了 notify-hub：把发送这件事收成一个 HTTP 接口，渠道和凭据集中放在一个服务里管理。项目地址：[notify-hub](https://github.com/CJSen/notify-hub)。

## 它的核心思路

一句话概括：一次调用，多路投递。

调用方只需要 POST 一个地址，带上 target、title、content 和 link。target 可以是单个通道名，也可以是一个分组名。发给分组时，组内启用的通道并行发送。

```bash
curl -X POST http://127.0.0.1:8080/api/v1/notify \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -H "X-Source: ci" \
  -d '{
    "target": "ops",
    "title": "构建失败",
    "content": "仓库: demo-api\n分支: main\n提交: 3f2a1b",
    "link": "https://ci.example.com/b/1287"
  }'
```

返回是很直接的 JSON：

```json
{ "errcode": 0, "errmsg": "ok" }
```

部分通道成功时返回 `207`，全部失败返回 `500`。标题、正文、链接在所有通道里都是纯文本，不用为每个平台单独适配格式。

<img src="/images/notify-hub/clitest.png" alt="命令行发送通知测试" style="max-width:100%; height:auto; display:block; margin:1rem auto;" />

## 几个设计上的选择

**单二进制**：Go 编写，使用纯 Go SQLite，`CGO_ENABLED=0` 可以直接交叉编译。Windows、Linux、macOS 配 amd64 和 arm64 一共六个平台，下载后就能跑，不用装数据库和其他依赖。

**兜底通道**：全部通道都失败时，消息会自动补发到指定的兜底通道。这是我最看重的一点，通知系统最怕的就是安静地丢消息。

**插件化通道**：每个渠道是一个独立目录，包含后端代码和前端资源。实现 `contract.Provider` 接口，放好 `meta.json`，再 `make generate` 就完成注册。仓库里的 `internal/provider/provider_demo` 是现成模板。

**内嵌管理台**：中英双语 WebUI 直接打包进二进制。QQ、钉钉、飞书这些支持扫码的渠道，可以在页面上扫码创建机器人，不用手抄凭据。

<img src="/images/notify-hub/首页.png" alt="管理台首页" style="max-width:100%; height:auto; display:block; margin:1rem auto;" />

**方便排查**：投递日志和重发、限流、重复内容抑制、通道健康自检、定时兜底演练都在里面。发不出去时能看到是哪个通道的问题，也能手动重发。

<img src="/images/notify-hub/投递日志.png" alt="投递日志" style="max-width:100%; height:auto; display:block; margin:1rem auto;" />

## 跑起来很简单

从 Releases 下载对应平台的压缩包，或者从源码构建：

```bash
make build          # 产出 ./notify-hub
./notify-hub serve  # 默认监听 0.0.0.0:8080
```

首次启动会打印两项信息，记得保存：

```text
WebUI 尚未初始化，请打开根路径完成创建管理员密码
  一次性初始化令牌：xxxx（同时写入 data/setup_token.txt）
首次启动：调用 Token 已生成（同时写入 data/initial_token.txt）
```

打开 <http://localhost:8080>，用初始化令牌设置管理员密码，然后新建通道，按需建分组。

<img src="/images/notify-hub/启动日志.png" alt="首次启动日志" style="max-width:100%; height:auto; display:block; margin:1rem auto;" />

对外提供几个基础接口：

| 方法     | 路径                | 用途              |
| ------ | ----------------- | --------------- |
| `GET`  | `/healthz`        | 存活检查            |
| `GET`  | `/readyz`         | 就绪检查（SQLite 可读） |
| `GET`  | `/api/v1/targets` | 列出可投递的通道与分组     |
| `POST` | `/api/v1/notify`  | 发送通知            |

管理接口在 `/admin/api/*`，仅 WebUI 会话可用。

## 现在支持的通道

| 通道       | 接入方式                         |
| -------- | ---------------------------- |
| QQ 机器人   | 扫码绑定，引导获取 openid，Bot API 投递  |
| Telegram | Bot Token 加 chat\_id         |
| 钉钉       | 企业内部应用机器人，扫码创建应用             |
| 飞书       | 企业自建应用，扫码创建并挑选目标             |
| Discord  | Bot Token 加频道 ID             |
| Slack    | Bot Token 或 Incoming Webhook |
| 邮件       | SMTP                         |
| 示例通道     | 插件开发模板，默认不启用                 |

日常运维也能直接用命令行：

```bash
notify-hub serve                                 # 启动服务
notify-hub send -target ops -content "hello"     # 本机直接发一条
notify-hub token info|reset                      # 查看或重置调用 Token
notify-hub channel add|list|show|enable|disable|test|rm
notify-hub group add|list|add-channel|rm-channel|rm
notify-hub fallback set|unset|show               # 全局兜底通道
notify-hub settings list|get|set                 # 查看或修改运行配置
notify-hub reset-password                        # 忘记管理员密码时重置
```

## 配置和备份

常用的环境变量有这些：

| 变量               | 默认值            | 说明                                           |
| ---------------- | -------------- | -------------------------------------------- |
| `NH_LISTEN`      | `0.0.0.0:8080` | 监听地址                                         |
| `NH_DATA_DIR`    | `./data`       | 数据目录                                         |
| `NH_MASTER_KEY`  | 空              | base64 编码的 32 字节密钥，留空则自动生成 `data/master.key` |
| `NH_TRUST_PROXY` | `false`        | 是否信任反代的 `X-Forwarded-For`                    |
| `NH_TZ`          | 系统时区           | 业务时区，影响日志与自检时间                               |

限流、兜底和通道凭据都在 WebUI 里改，即时生效。备份时把整个 `data/` 目录拷走就行。这里要留个心：主密钥 `master.key` 丢了以后，库里加密的字段就恢复不出来了，备份时别漏掉它。

## 最后

这个项目的出发点很朴素：我不想再为每个小项目重复写通知代码。现在不管是 CI 构建结果，还是服务器上跑的定时任务，都统一发到 notify-hub，再由它分发到各个渠道。

版本号只在根目录 `VERSION` 文件里维护，改完打上同名 tag，GitHub Actions 会自动构建六个平台并发布 Release。想加新渠道的话，照着 `internal/provider/provider_demo` 改就行。

项目欢迎提 issue 和 PR。如果觉得有用，麻烦去 [notify-hub](https://github.com/CJSen/notify-hub) 点个 star。
