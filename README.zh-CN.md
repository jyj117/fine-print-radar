# 🛡️ Fine-Print Radar（隐藏条款与消费陷阱雷达）

> **在点击「同意协议」「免费试用」或「立即付款」之前，3 秒扒出网页里的自动续费套路、隐藏附加费、苛刻退改规则与 AI 数据训练霸王条款。**

[**English Documentation**](./README.md) | [**简体中文**](./README.zh-CN.md) | [**⬇️ 一键下载 Chrome 导入包 (`fine-print-radar.zip`)**](https://github.com/jyj117/fine-print-radar/releases/latest/download/fine-print-radar.zip)

<p align="center">
  <img src="./assets/demo-preview.png" alt="Fine-Print Radar 防坑前后对比效果" width="100%" />
</p>

---

## 为什么需要这款 Chrome Skill？

当你用普通提示词让 AI *“总结一下这个页面”* 时，AI 往往只会顺着商家的营销文案复读优点（例如：*“首月免费试用！专业版仅需 $9/月，功能丰富！”*）。

**`fine-print-radar` 专为「逆向排雷与消费者防坑」设计。** 它内置了一份系统化的 **6 大维度消费与协议暗黑套路核查表**（[`references/trap-checklist.md`](./skills/fine-print-radar/references/trap-checklist.md)），不看广告吹嘘，专门扫描藏在页脚星号（`*`）、折叠 FAQ 和冗长用户协议里的小字陷阱：

- 💳 **订阅与自动续费陷阱** — “按月标价、按年一次性扣款”、免费试用绑卡静默转年费、次年续费暴涨、会员到期前 24~72 小时提前自动扣费。
- 🚪 **“易进难出”的退订与退款门槛** — 一键开通却必须打电话/发邮件/找人工客服才能取消、要求提前 7~30 天申请退订、“无理由退款”一旦下载或使用即失效。
- 💸 **隐藏费用与电商文字游戏** — 结账才冒出来的服务费/清洁费/平台费、默认勾选的保险/加速包、“定金”（不可退）与“订金”文字游戏、高额退货折旧费。
- 🤖 **隐私权与 AI 模型训练条款** — 默认授权平台拿你上传的私人文档、代码、照片去训练 AI 大模型；即使注销账号仍不可撤销的永久内容授权。
- ⚖️ **法律免责与封号风险** — 强制仲裁放弃起诉权、“终身会员（Lifetime）”仅限 v1 版本、单方面涨价或缩水额度不发邮件通知、无故封号且余额不退。
- 🗂️ **跨标签页防坑横评** — 同时打开多家 SaaS 软件、酒店机票或商品页面时，一键横向对比谁家的条款最透明良心。

**零幻觉原则**：报告中指出的每一条风险，都会强制**附上网页原文原句引用**，同时标出**页面刻意隐瞒未披露的关键信息**，并给出付款前的具体防御动作。

---

## 🚀 3 步安装到 Google Chrome（无需写代码）

1. 前往 [Releases 页面](https://github.com/jyj117/fine-print-radar/releases/latest) 直接下载 [**`fine-print-radar.zip`**](https://github.com/jyj117/fine-print-radar/releases/latest/download/fine-print-radar.zip)。
2. 打开电脑端 Chrome 浏览器，在地址栏输入 **`chrome://skills`** 回车（或点击右上角 **⋮** 菜单 → **Extensions and skills** → **Manage skills**）。
3. 点击 **Upload file**（上传），选择刚下载的 `fine-print-radar.zip`（或解压后的 `fine-print-radar` 文件夹）。
4. **开始使用**：浏览任意软件定价页、会员开通页、电商预售规则或用户协议/隐私政策时，打开 Chrome 右上角的 **Gemini 侧边栏**，输入 **`/fine-print-radar`** 回车即可！（也可以在 `chrome://skills` 中为它开启自动触发）。

### 开发者 / AI Agent 命令行一键安装

本技能完全遵循开放的 [`SKILL.md` (Agent Skills)](https://agentskills.io) 规范，同样支持一键安装到 Claude Code、Cursor、Gemini CLI、Antigravity 等工具：

```bash
npx skills add jyj117/fine-print-radar
```

---

## 🔍 实测效果对比

**普通提问**（*“帮我总结这个会员页”*）：
> *“Pro 计划每月 $9，提供 7 天免费试用，包含无限项目与云同步功能。”*

**调用 `/fine-print-radar` 后的输出**：
> **总体风险评级**：🔴 高风险（存在明显扣费/霸王条款隐患）  
> **一句话结论**：所谓“$9/月”在 7 天试用结束后会**一次性扣走全年 $108（约 ¥780）**，不支持任何退款，且默认允许拿你上传的文件去训练 AI。
>
> ### 发现的隐藏条款与套路
> - 🔴 **[订阅计费 — 按月展示按年扣款 + 试用静默扣费]**：试用必须先绑卡，若未在到期前至少 24 小时取消，将直接按年一次性扣除 $108。
>   > *原文依据*：`" *$9/month billed annually ($108/yr) automatically after your 7-day trial ends unless cancelled at least 24 hours before trial expiration."`
> - 🔴 **[退款限制 — 全额不可退]**：一旦忘记取消导致扣款，哪怕一天没用也不退还任何剩余月份费用。
>   > *原文依据*：`"All subscription charges are final and non-refundable, including partial months or unused annual terms."`
> - 🔴 **[数据与隐私 — 默认开启 AI 训练授权]**：平台默认有权使用你上传的文档训练其机器学习模型。
>   > *原文依据*：`"You grant us a license to process and use User Content to train, tune, and improve our machine learning models."`
>
> ### 下单 / 点同意前必做动作
> 1. 开通试用后**立刻**进入 `Settings → Billing` 关闭自动续费（或使用额度设为 $1 的虚拟信用卡绑卡）。
> 2. 上传工作资料前，先到 `Settings → Privacy & Data` 手动关闭 `"Improve AI models"` 开关。

---

## 🛠️ 自定义你的专属“避坑红线”

你可以打开 [`skills/fine-print-radar/references/trap-checklist.md`](./skills/fine-print-radar/references/trap-checklist.md)，把你个人或公司采购最在意的红线（例如：*“必须支持开具增值税专票”*、*“数据不得出境”*、*“禁止不支持网页端一键退订的服务”*）直接加进清单里，重新导入 `chrome://skills` 即可生效。

---

## 🤝 欢迎共建避坑库

如果你在日常网购、买软件订阅或签协议时发现了新型文字游戏或暗黑模式，欢迎提交 Issue 或 PR 补充到 [`trap-checklist.md`](./skills/fine-print-radar/references/trap-checklist.md) 中，帮更多人避坑！

## 📄 开源协议

基于 [MIT License](./LICENSE) 开源。
