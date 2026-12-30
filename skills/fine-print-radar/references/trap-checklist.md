# Consumer, Subscription & Agreement Trap Checklist

Use this checklist when auditing any webpage, checkout screen, pricing table, promotional campaign, privacy policy, or terms of service. Assign severity using:
- **🔴 High Risk**: Direct unexpected financial loss, irreversible rights waiver, non-refundable lock-in, or sensitive user data/code used for AI training without explicit opt-in.
- **🟡 Medium Risk**: Non-obvious restrictions, extra cancellation steps, conditional pricing, or missing disclosures that could surprise an average user.

---

## 1. Subscription & Billing Traps
- **Annual-Billed-as-Monthly Pricing** (🟡/🔴): Headline price displays a low monthly rate (e.g., `$9.99/mo`) while fine print charges the full annual amount upfront (`$119.88 billed annually`).
- **Silent Free-Trial Conversion** (🔴): "Free trial" requires a credit card or payment method upfront and automatically bills a full period (especially an annual plan) the moment the trial expires without requiring re-confirmation.
- **Introductory Teaser Rate / Renewal Price Jump** (🔴): Heavy first-cycle discount (e.g., `$1 first month` or `70% off first year`) that auto-renews at 2x–5x the initial price.
- **Early Auto-Deduction Window** (🟡/🔴): Auto-renewal charges the user's account 24–72 hours *before* the current billing cycle actually ends (common in mobile app & domestic VIP memberships, e.g., 提前24小时自动扣费).
- **Minimum Seat / Usage Overage Auto-Billing** (🟡/🔴): Per-seat plans enforcing a minimum seat count (e.g., "minimum 3 users") or pay-as-you-go tiers that automatically bill uncapped overages once credits/tokens run out.

## 2. Cancellation & Refund Friction ("Roach Motel")
- **Asymmetric Cancellation Barrier** (🔴): One-click online sign-up, but cancellation requires phoning customer service during specific hours, sending an email/letter, chatting with a retention agent, or paying an early-termination fee.
- **Advance Notice Window Trap** (🔴): Requires cancelling 7, 14, or 30+ days *prior* to the renewal date, meaning a user who cancels 2 days before renewal is still billed for the next cycle.
- **Strict No-Refund / Non-Prorated Cancellation** (🟡/🔴): "All sales are final", "non-refundable under any circumstances", no pro-rated refund for unused months on annual plans, or refunding only into expiring store credits instead of original payment method.
- **Usage-Voided Refund Guarantee** (🔴): Advertises a "14-day / 30-day money-back guarantee", but fine print voids eligibility as soon as the user downloads a file, uses X credits, or logs in more than once.

## 3. Hidden Fees, Drip Pricing & E-Commerce Wordplay
- **Mandatory Drip Fees** (🔴): Headline price excludes mandatory service fees, cleaning fees, resort/facility fees, booking/platform fees, or handling charges added only at final checkout.
- **Pre-Checked Add-Ons / Bundled Upsells** (🔴): Pre-selected insurance, priority support, extended warranty, VIP speed-up packs (默认勾选保险/加速包/增值服务), or recurring add-on memberships.
- **Deposit Wordplay ("定金" vs. "订金")** (🔴): In Chinese e-commerce pre-sales or service contracts, **"定金"** is legally non-refundable if the buyer cancels (and forfeits balance discount rules), whereas **"订金"** is a refundable advance. Flag any non-refundable deposit rule clearly.
- **Return Shipping & Restocking Penalties** (🟡/🔴): "Free shipping" on purchase, but buyer pays return freight plus a 10%–25% restocking/repackaging fee.

## 4. Privacy, Content Ownership & AI Training Clauses
- **Default Opt-In for AI Model Training** (🔴): Grants the service permission by default to use user prompts, uploaded documents, private code, voice/photos, or outputs to train, fine-tune, or improve generative AI / machine-learning models.
- **Overbroad Perpetual Content License** (🔴): User grants a worldwide, irrevocable, perpetual, royalty-free, sublicensable right to reproduce, modify, or commercialize user-uploaded content—especially if the license survives content or account deletion.
- **Third-Party Data Selling & Cross-Context Sharing** (🟡/🔴): Shares or sells personal data, browsing telemetry, or contact details with "advertising partners", "affiliates", or data brokers by default.
- **Biometric / Sensitive Data Retention** (🔴): Retains face, voiceprint, ID documents, or workspace telemetry indefinitely without a self-serve deletion option.

## 5. Legal, Liability & Account Risk Clauses
- **Forced Binding Arbitration & Class-Action Waiver** (🟡/🔴): Strips users of the right to sue in public court or participate in class-action lawsuits.
- **Unilateral Modification Without Direct Notice** (🟡/🔴): Reserves the right to alter pricing, features, quotas ("unlimited" fair-use caps), or terms at any time solely by updating the webpage without notifying users via email.
- **Discretionary Termination & Balance Forfeiture** (🔴): Allows suspending or terminating an account "at sole discretion without cause" while forfeiting all prepaid credits, lifetime access, or remaining subscription balance.
- **"Lifetime Deal" Caveats** (🔴): "Lifetime access" defined in fine print as the lifetime of a specific product version (e.g., v1 only) rather than continuous updates or user lifetime.

## 6. Marketing & Urgency Dark Patterns
- **Conditional Headline Numbers** (🟡): Tiny qualifiers ("up to 80% off", "as low as", "for qualifying new annual accounts only") hiding strict eligibility thresholds.
- **Artificial Scarcity / Countdown Timers** (🟡): Resetting timers or vague stock claims pressuring instant payment before reading terms.

---

## Critical Omissions to Check on Pricing / Checkout Pages
If the active page is a pricing, checkout, or sign-up page, check whether any of these essential facts are **completely missing**:
1. What happens after the free trial or promotional period ends (exact renewal price & billing cycle)?
2. Is there a refund policy or money-back window, and what conditions apply?
3. How can the user cancel (self-serve dashboard button vs. contacting support)?
4. Are taxes, VAT, or mandatory processing fees included or excluded?
5. For AI/cloud tools: are user uploads/prompts used for model training on this tier?
