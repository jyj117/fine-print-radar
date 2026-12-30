# 🛡️ Fine-Print Radar (`fine-print-radar`)

> **Catch hidden fees, auto-renewal traps, strict refund rules, and AI data-training clauses before you click "Agree" or "Pay".**  
> **隐藏条款与消费陷阱雷达** — 专为 **Google Chrome (`chrome://skills` / Gemini in Chrome)** 及所有兼容 **`SKILL.md`** 规范的 AI Agent 打造的防坑排雷技能。

[**English**](./README.md) | [**简体中文说明文档**](./README.zh-CN.md) | [**⬇️ Download Ready-to-Import Chrome Skill (`fine-print-radar.zip`)**](https://github.com/jyj117/fine-print-radar/releases/latest/download/fine-print-radar.zip)

[![Agent Skills Spec](https://img.shields.io/badge/SKILL.md-Open%20Standard-blue)](https://agentskills.io)
[![Chrome Skills Ready](https://img.shields.io/badge/Google%20Chrome-chrome%3A%2F%2Fskills-4285F4?logo=googlechrome&logoColor=white)](https://github.com/jyj117/fine-print-radar/releases/latest)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)

<p align="center">
  <img src="./assets/demo-preview-en.png" alt="Fine-Print Radar — Before vs. After Anti-Trap Comparison" width="100%" />
</p>

---

## Why Fine-Print Radar?

When you ask a general AI to *"summarize this page"*, it usually repeats the merchant's marketing highlights (`"Great value! Free 7-day trial! Only $9/mo!"`).

**Fine-Print Radar flips the perspective.** Backed by a curated **6-dimension consumer & contract dark-pattern checklist** ([`references/trap-checklist.md`](./skills/fine-print-radar/references/trap-checklist.md)), it ignores sales hype and audits the page strictly for traps that cost you money, lock in your subscription, or give away your data rights:

- 💳 **Subscription & Auto-Renewal Traps** — Annual plans disguised as monthly prices, silent free-trial credit card charges, steep Year-2 renewal price hikes, early auto-deductions.
- 🚪 **"Roach Motel" Cancellation & Refund Barriers** — 1-click sign-up vs. phone/email-only cancellation, 30-day advance notice traps, *"money-back guarantees"* voided the moment you actually use the product.
- 💸 **Hidden & Drip Pricing** — Service/cleaning/resort fees, pre-checked insurance/add-on boxes, non-refundable deposit wordplay (e.g., `定金` vs. `订金`).
- 🤖 **AI Model Training & Privacy Rights** — Default opt-in clauses allowing platforms to train AI models on your private documents, code, or photos; irrevocable perpetual content licenses.
- ⚖️ **Legal & Account Gotchas** — Forced arbitration, class-action waivers, *"lifetime deals"* restricted to v1, unilateral price/quota changes, account termination without refund.
- 🗂️ **Multi-Tab Deal Comparison** — Open 2–4 competing SaaS pricing or booking tabs and compare which vendor has the cleanest, safest terms side-by-side.

Every flagged risk comes with an **exact verbatim quote** from the page (zero hallucination) plus **actionable defensive steps** before you pay.

---

## 🚀 Quick Install

### Option 1: Google Chrome (`chrome://skills` — Gemini in Chrome)

1. Download [**`fine-print-radar.zip`**](https://github.com/jyj117/fine-print-radar/releases/latest/download/fine-print-radar.zip) from the [latest GitHub Release](https://github.com/jyj117/fine-print-radar/releases/latest).
2. Open Google Chrome and navigate to **`chrome://skills`** (or click the **⋮** menu → **Extensions and skills** → **Manage skills**).
3. Click **Upload file** and select `fine-print-radar.zip` (or extract and upload the `fine-print-radar` folder).
4. On any pricing page, checkout flow, or Terms of Service, open **Gemini in Chrome**, type **`/fine-print-radar`**, and hit Enter! *(You can also toggle **Automatic use** on at `chrome://skills`.)*

### Option 2: CLI Install for AI Agents (`npx skills`)

Compatible with Claude Code, Cursor, Gemini CLI, Antigravity, GitHub Copilot, Windsurf, and any client supporting the open `SKILL.md` standard:

```bash
npx skills add jyj117/fine-print-radar
```

---

## 🔍 Example Output (Before vs. After)

**Without Fine-Print Radar** (*"Summarize this pricing page"*):
> *"Pro Plan costs $9/month and starts with a free 7-day trial. Includes unlimited projects and cloud sync."*

**With `/fine-print-radar`**:
> **Overall Risk Level**: 🔴 High Risk  
> **Bottom Line**: "$9/mo" actually charges **$108 upfront** immediately after the 7-day trial, is strictly non-refundable, and uses your uploaded files for AI training by default.
>
> ### Flagged Traps & Clauses
> - 🔴 **[Billing — Annual Billed as Monthly + Silent Trial Conversion]**: You must enter a credit card for the 7-day trial; unless cancelled 24 hours prior, you are billed $108 in one lump sum.
>   > *Evidence:* `"*$9/month billed annually ($108/yr) automatically after your 7-day trial ends unless cancelled at least 24 hours before trial expiration."*
> - 🔴 **[Refunds — No Refunds or Proration]**: If you forget to cancel on Day 7, you cannot get the $108 back.
>   > *Evidence:* `"All subscription charges are final and non-refundable, including partial months or unused annual terms."*
> - 🔴 **[Privacy — Default AI Model Training]**: Your uploaded documents are used to train their models unless you manually opt out.
>   > *Evidence:* `"You grant us a license to process and use User Content to train, tune, and improve our machine learning models."*
>
> ### Pre-Payment Action Checklist
> 1. Right after starting the trial, go to **Settings → Billing** and cancel auto-renewal immediately (or bind a virtual card with a $1 limit).
> 2. Navigate to **Settings → Privacy & Data** and toggle off *"Improve AI models"* before uploading work files.

---

## 📁 Repository Structure

```text
fine-print-radar/
├── skills/
│   └── fine-print-radar/
│       ├── SKILL.md                      # Core skill metadata & audit workflow
│       └── references/
│           └── trap-checklist.md         # 6-category consumer & contract trap checklist
├── README.md                             # English documentation
├── README.zh-CN.md                       # Simplified Chinese documentation (简体中文)
└── LICENSE                               # MIT License
```

---

## 🛠️ Customizing for Your Own Redlines

Want to enforce personal or company procurement rules (e.g., *"Flag any vendor without SOC 2 Type II"*, *"Reject non-EU GDPR data residency"*, or *"Warn if cancellation isn't self-serve"* )?

1. Edit [`skills/fine-print-radar/references/trap-checklist.md`](./skills/fine-print-radar/references/trap-checklist.md) and add your custom bullet points.
2. Re-upload the `fine-print-radar` folder at `chrome://skills`. Gemini will automatically enforce your custom rules on every audit.

---

## 🤝 Contributing

Found a sneaky new subscription dark pattern, airline/hotel drip fee, or Terms of Service loophole? PRs and Issues adding new patterns to [`trap-checklist.md`](./skills/fine-print-radar/references/trap-checklist.md) are warmly welcome!

## 📄 License

Released under the [MIT License](./LICENSE).
