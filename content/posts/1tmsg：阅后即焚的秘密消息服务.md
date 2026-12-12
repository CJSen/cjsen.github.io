---
title: "1tmsg：阅后即焚的秘密消息服务"
date: 2026-09-14T02:27:00+08:00
draft: false
summary: "一个跑在 Cloudflare 上的自部署小工具：把密码、密钥、内部链接发给别人，对方看一次，服务器上的内容立即删除。"
tags:
  - "useful"
  - "selfmade"
  - "随笔"
toc: true
---

> 一个跑在 Cloudflare 上的自部署小工具：把密码、密钥、内部链接发给别人，对方看一次，服务器上的内容立刻删除。

## 为什么要做这个

有些东西不适合长期留在聊天记录里。一个临时密码、一把 API Key、一个内部地址，发出去之后过几天再看，就已经没人记得它是否还有效；更麻烦的是，聊天记录会被同步、备份、转发，内容一旦发出去就很难收回来。

现成的方案不少，但要么需要自己维护一台服务器和数据库，要么得注册账号，要么界面和部署流程都偏重。我想要的是更轻的东西：不需要账号，不需要 VPS，不需要装数据库，对方打开一次就销毁。

于是有了 [1tmsg](https://github.com/CJSen/1tmsg)。它跑在 Cloudflare Workers 上，加密在浏览器里完成，服务器只保存一段看不懂的密文。

<img src="/images/1tmsg/创建页.png" alt="1tmsg 创建页" style="max-width:100%; height:auto; display:block; margin:1rem auto;" />

## 30 秒说清楚它做了什么

* **适合**：一次性密码、API Key、内部地址、临时凭证，以及不想留在聊天记录里的文字
* **不适合**：长期存档、多人协作、需要审计留痕的场景
* **隐私怎么保证**：解密密钥在链接的 `#` 之后，浏览器负责加解密，服务器既没有密钥也没有明文
* **怎么销毁**：默认阅后即焚，打开一次就删除密文；也可以设置过期时间、查看次数和访问密码

简单说，你在页面里填的内容，Cloudflare 也看不到。

## 部署大概五分钟

准备工作只有三样：一个 Cloudflare 账号，命令行部署时再装上 Git 和 Node.js 22 及以上版本。

项目提供两种版本，区别只在于要不要图片功能：

* **仅文字，默认** — `wrangler.jsonc`：文字和 Markdown，不需要 R2，也不用绑支付方式
* **支持图片** — `wrangler.images.jsonc`：可以发图片，需要开通 Cloudflare R2 并建桶

两份配置的差别就是一段 `r2_buckets`。图片密文存在 R2 里，而 R2 开通时需要绑定支付方式。不想绑卡的话，直接用默认的仅文字版本就行。

命令行部署的步骤很短：

```bash
git clone https://github.com/<你的账号>/1tmsg.git
cd 1tmsg
npm install
npx wrangler login
npm run deploy
```

需要图片功能时，先开通 R2 并建桶，再加一条七天自动清理的兜底规则：

```bash
npx wrangler r2 bucket create 1tmsg-blobs
npx wrangler r2 bucket lifecycle add 1tmsg-blobs expire-old --expire-days 7
```

部署时用 `-c` 指定图片版配置：

```bash
npm run deploy -- -c wrangler.images.jsonc
```

<img src="/images/1tmsg/cf-deploy.png" alt="Cloudflare Workers 部署配置" style="max-width:100%; height:auto; display:block; margin:1rem auto;" />

部署完成后，终端会打印一个形如 `https://1tmsg.<你的账号>.workers.dev` 的地址。打开它就能用，把这个地址分享给需要的人即可。也可以到 Workers 控制台配一个自定义域名，方便记忆。

除了命令行，仓库还提供了 Deploy to Cloudflare 一键按钮和网页部署方式。一键部署适合体验，后续更新需要重新部署；想跟着上游代码更新，还是推荐 fork 后用网页部署或命令行部署。

## 一个仓库部署多套配置

这点我觉得挺实用。在 fork 出来的仓库里新建一份 `wrangler.me.jsonc`，部署时用 `-c` 指定它，同一份代码就能按不同配置部署成多个 Worker。

```bash
npm run deploy -- -c wrangler.me.jsonc
```

这类自定义配置文件默认不进版本库，`.gitignore` 里的 `wrangler*.jsonc` 已经覆盖，只有 `wrangler.jsonc` 和 `wrangler.images.jsonc` 是例外。好处是自己的域名、桶名、功能开关都留在本地，`git pull` 更新上游代码时不会冲突。

文件名必须用 `.jsonc` 结尾。Wrangler 按扩展名判断配置格式，不认的后缀会被整份忽略。

## 用起来是什么样

1. 打开自己的服务地址，填写内容，支持 Markdown；图片版还能直接粘贴或拖入图片
2. 按需选择阅后即焚、过期时间、可查看次数和访问密码，然后点创建并复制链接
3. 把链接发给对方。对方打开一次，内容在浏览器里解密显示，服务器上的密文同时删除

<img src="/images/1tmsg/创建成功.png" alt="创建成功后的链接" style="max-width:100%; height:auto; display:block; margin:1rem auto;" />

<img src="/images/1tmsg/效果1.png" alt="对方打开后的查看效果" style="max-width:100%; height:auto; display:block; margin:1rem auto;" />

默认的限制大致是这些：文本内容最大 10 MB，过期时间 3 分钟到 7 天，可查看次数 1 到 100 次，访问密码至少 6 位，连续输错 10 次销毁消息，每个 IP 每分钟最多创建 30 条。图片版另外有单张 10 MB、最多 8 张、合计 50 MB 的限制，全站图片总容量默认 5 GB。

## 安全上做了哪些事

**明文只在浏览器里存在。** 加解密都在本地完成，服务器只负责存取密文。即使数据库泄露，拿到的也只是密文和过期时间这类元数据。

**解密密钥放在链接的 `#` 之后。** 按浏览器规范，这部分内容不会发给服务器，页面打开后也会立刻从地址栏抹掉。

**页面零外部依赖。** 不加载 CDN、统计脚本、外部字体和图片，所有前端代码都来自项目自己；页面上也没有内联脚本，配合严格的 CSP 和安全响应头，第三方很难往解密页面里塞东西。

**唯一的本地存储是语言偏好。** 只有点了右上角的语言切换按钮，浏览器才会记一个 `zh` 或 `en`，不含消息内容或密钥。

技术栈是 TypeScript 加 Web Crypto，服务端用 Cloudflare Workers 和 Durable Objects（SQLite）。开启图片功能时再加一个私有 R2 桶。不需要 VPS、MySQL 或 Redis。完整的安全模型和设计取舍写在仓库的 `docs/spec.md` 里。

图片版还有一条全站容量红线：创建带图片的消息时，先按申报的体积在全局计数器里原子预留空间，预留不到就直接返回 `507`，消息不会被创建。消息销毁、上传超时或到期清理时，预留会原样归还，每条消息最多归还一次。计数器放在一个独立的 Durable Object 里，并发创建也不会把总量刷过上限。

## 关于合法使用

这部分得说清楚。1tmsg 是自部署工具，作者不运营任何公开实例，也拿不到任何实例里的数据。解密密钥只在链接的 `#` 之后，这在技术上决定了任何人都无法审查实例内容。因此，合规与法律责任由部署者和使用者自行承担。

项目仅限合法用途，不得用于传播违法信息、处理他人个人信息或协助犯罪活动。如果你打算把实例对外开放，建议先做几件事：配好 Cloudflare 账号的 abuse 联系人，在 `vars.ABUSE_CONTACT` 里填一个真实可用的举报邮箱或网址，准备好收到举报后的处置动作，并把处置过程记录在案。也可以考虑用 Cloudflare Access 把访问范围收窄到熟人。

## 最后

这个项目的目标很小：让一段敏感内容安全地送到另一个人手里，看完就没了。部署不需要花钱，免费的 Workers 和 Durable Objects 额度足够日常使用；不想绑卡就走默认的仅文字版本，整个流程不会碰到 R2。

项目基于 MIT 许可开源，欢迎去 [1tmsg](https://github.com/CJSen/1tmsg) 看看。如果觉得有用，麻烦点个 star。
