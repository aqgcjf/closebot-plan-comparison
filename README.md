# CloseBot Growth Plan: What It Costs, What HIPAA and 99.998% Uptime Actually Buy You, and When the $64 Core Plan Is Enough (Full Plan Comparison)

CloseBot doesn't publish a price for the Growth plan. The plans page lists it as "custom" and describes it in a single line: for those needing SLAs, compliance, quarterly audits, or high volume. Every other tier on that page has a number attached, including the $0 Free plan and Core at $64/month with up to 100k AI replies.

So the direct answer to "how much is the CloseBot Growth plan" is that you have to ask, and what you're negotiating for is compliance paperwork plus an uptime guarantee. Below is what's actually inside Growth, what Core already covers for $64, and how to work out which one you need before you get on a sales call.

> **Short version:** Growth is quote-only. It adds HIPAA compliance with signed BAAs, quarterly audits, 99.998% priority uptime, priority support, advanced analytics and a dedicated Enterprise builder. If you sell to clinics or anyone touching health data, that list *is* the product. If you run ordinary lead-gen clients, Core at $64/month with up to 100k AI replies and unlimited seats covers it.
> 👉 [Compare the Free, Core and Growth plans](https://closebot.com/plans?fpr=li87)

## All three plans side by side

The plans page was last dated June 19, 2026, and this is what it shows. Paid plans are month to month, and each one includes a 7-day trial before billing starts.

| Plan | Price and billing | AI replies | What you get | Get started |
| --- | --- | --- | --- | --- |
| **Free** | $0, free forever while you stay at 100 messages or less | 100/month | 1 team seat, unlimited AI agents, unlimited account connections and uploads, custom dashboards. No extra seats, no 24/7 human support. | [Start free](https://closebot.com/plans?fpr=li87) |
| **Core** | **$64/month USD**, month to month, 7-day trial | Up to 100k | Unlimited team seats and training uploads, advanced agent actions, templates, 24/7 human support, white label client portal, re-bill all costs | [Start Core for $64 a month](https://app.closebot.com/settings?tab=subscription&plan=business&toggle=monthly&fpr=li87) |
| **Growth** | **Custom quote**, month to month | Custom | HIPAA compliance, quarterly audits, 99.998% priority uptime, priority support, advanced analytics, 50+ templates, and in practice a dedicated Enterprise builder | [Request Growth pricing](https://closebot.com/plans?fpr=li87) |

There is no annual price shown on the page, and no public figure for Growth anywhere on CloseBot's site. Anyone quoting you a specific Growth number is guessing.

## What Growth actually adds, item by item

The gap between Core and Growth is not agents or seats. Core already gives you unlimited team seats, unlimited training uploads and up to 100k AI replies. Growth sells assurance.

**HIPAA compliance, with the BAA chain completed.** CloseBot signs a business associate agreement with the customer, and it has stated that it holds BAAs with every vendor in its stack, including its LLM and infrastructure providers. That last part is what most agencies miss. A BAA with your AI vendor means little if lead data passes through Zapier or Make.com on the way to the client's booking system, because those tools won't sign one. The compliance boundary has to cover the whole path.

**Quarterly audits.** Recurring reviews on a quarterly cadence, which is the kind of documentation healthcare clients and their compliance officers ask for. If a prospect has ever sent you a security questionnaire, you know why this is on the list.

**99.998% priority uptime.** Written as arithmetic: 0.002% of a year is roughly ten minutes of downtime. Priority means your traffic sits ahead of everyone else's when something goes wrong. For an agency whose client-facing promise is "the AI answers every lead," that's the difference between a bad afternoon and a cancelled contract.

**Priority support.** Core includes 24/7 human support. Growth moves you up the queue.

**Advanced analytics.** Conversation and outcome reporting detailed enough to show a client what the agent did with their leads. One agency in CloseBot's own case library uses it to demonstrate value in client reviews instead of asking clients to take it on faith.

**A dedicated Enterprise builder.** This isn't on the plans page checklist, but it shows up in practice. Growth customers get a named person who builds and maintains their agents and acts as the main point of contact, plus Done For You work on integrations that need real engineering.

## When Core is enough, with the math

A third-party review calculated agency costs by taking the $64 Core fee and adding the published $0.012 per message that agencies are billed and can re-bill. These are the agency's costs before any markup:

| Agency setup | Messages/month | Message cost at $0.012 | Total with Core |
| --- | --- | --- | --- |
| 3 clients × 1,000 messages | 3,000 | $36 | **$100** |
| 10 clients × 2,000 messages | 20,000 | $240 | **$304** |
| 25 clients × 2,000 messages | 50,000 | $600 | **$664** |

Read the bottom row again. Twenty-five clients generating 50,000 messages a month costs $664 all-in, which is half of Core's 100k allowance. Volume by itself is a weak reason to move up a tier. What pushes an agency to Growth is a client who needs a BAA, or a contract that specifies uptime.

If your book of business is home services, real estate, fitness or coaching, Core is the plan. You get the white label portal, the re-billing on messages, storage, seats and tokens, and unlimited seats for your team.

👉 [Start on Core for $64 a month](https://app.closebot.com/settings?tab=subscription&plan=business&toggle=monthly&fpr=li87)

## What Growth looks like in production: 43 clinics, 9,200 replies a month

CloseBot published a case study in October 2026 on MedSpa Media Group, a med spa marketing agency that moved onto the Growth plan (Enterprise) in April 2026. The numbers give a concrete sense of the scale Growth is built for:

- 43 med spas on the roster
- 800 to 900 new inbound leads per week
- 9,200 AI replies in the past month, roughly 300 a day
- About 251 team hours saved per month, estimated by CloseBot from replies sent, fields updated and tags added
- Zero days of AI downtime since joining

The instructive part is the Zenoti integration. Zenoti has an API, but booking a med spa appointment isn't one call. The flow has to add a service to a cart, get a booking ID, check availability, book the slot, then check whether a consultation fee applies. The agency had been through roughly six developers on the problem, and the only working versions ran through Make.com or Zapier, neither of which is HIPAA compliant. CloseBot's Enterprise team rebuilt it inside the HIPAA environment. That is the practical meaning of the Growth tier: hard integrations built by someone else, inside a compliant boundary.

The same case notes a product change worth knowing about. Previously, publishing edits to an agent left leads mid-conversation on the old version. Now every active conversation moves to the newest version when you publish. Agencies that launch offers frequently get the change immediately, without a split between old and new flows.

## Billing rules that decide your real cost

A few details sit in the FAQ rather than the plan cards, and they change what you actually pay.

**One message equals one segment, with an exception.** If you unlock the Agent Node's extended capabilities, such as many tools or unlimited instruction size, billing switches to token costs and a single message can consume several segments. Heavy agents cost more than the message count suggests, so budget conservatively if you build that way.

**Business plans carry no per-message cost inside the limit.** Go over and you can enable wallet-based overage protection to keep agents running. Agencies are billed $0.012 per message and set their own markup.

**No refunds.** CloseBot states this plainly. The replacement is a free plan capped at 100 messages a month plus a 7-day trial of any paid plan before you're charged. You don't need a credit card to start, and you can upgrade, downgrade or cancel at any time.

**No bring your own API key.** CloseBot's stated reason is security: letting customers plug in their own model keys would undermine the compliance posture it sells on Growth. Your model spend is inside the plan price.

**Native CRM integrations are HubSpot and HighLevel**, with LeadConnector and Stripe wallets for agency billing. On any other CRM you're looking at webhook work, which matters more if you're weighing Growth for a client on a niche platform.

👉 [Try any paid plan free for 7 days](https://closebot.com/plans?fpr=li87)

## How to get a Growth quote, and what to ask

Growth has no self-serve checkout, so the path is the plans page and a conversation with sales. Five questions will save you a round of emails:

1. **Does the BAA cover subprocessors?** Ask for confirmation that it extends to the LLM and infrastructure providers, not just CloseBot itself. Your client's compliance officer will ask.
2. **What does the SLA commit to in writing?** 99.998% priority uptime is the headline. Get the measurement window, the exclusions, and what happens if it's missed.
3. **What do quarterly audits deliver?** A report, a call, a remediation list. Ask for a sample.
4. **How is volume priced above the included allowance?** Growth is quoted per customer, so the message ceiling and the overage rate are negotiable line items, not fixed numbers.
5. **Are Enterprise builder hours included, and how many?** The MedSpa case shows real engineering work on a booking system integration. Find out where that stops being free.

## How it compares to a few alternatives

For context, without steering you anywhere: Stammer.ai starts at $49/month with white labeling at $99 and no free plan, and covers voice as well as chat. HighLevel's AI Employee is $50/month per sub-account on top of a HighLevel subscription, so costs climb with each client you add, and it only works inside HighLevel. YourGPT quotes custom and publishes no reseller rates.

CloseBot's structural difference is that agencies pay per message across all clients rather than per client seat, which is why the 25-client example above lands at $664 instead of scaling linearly with headcount. Its structural weakness is CRM reach: if your clients live somewhere other than HighLevel or HubSpot, the native actions thin out fast.

Independent signals are positive but should be read as what they are. G2 shows 4.8 out of 5 from 197 reviews, checked in November 2026. One review site scored it 8.8/10 overall, with integrations as the lowest sub-score at 8.0 and user sentiment the highest at 9.5. CloseBot's own marketing cites 1M+ booked appointments, 150k+ daily messages and 1,000+ agencies, which are company-published figures rather than audited ones.

## Which plan fits

Run the decision in this order:

- **Testing the platform, or under 100 replies a month?** Free. It stays free at that volume, and you get unlimited agents to build with.
- **Running an agency on HighLevel or HubSpot, no healthcare clients?** Core at $64. The white label portal, re-billing and unlimited seats are all there, and 100k replies covers a book of business well past 25 clients.
- **Any client handling protected health information?** Growth. There is no compliant workaround at the Core tier, and stitching together third-party automation tools is exactly the failure mode the MedSpa case describes.
- **A contract that specifies uptime or requires audit documentation?** Growth. Those are contract terms, and only one tier carries them.

Before you commit, confirm two things: whether your clients' booking systems need custom integration work, and whether the message volume you're projecting fits inside the quoted allowance. Both change the number on the contract more than the sticker price does.

👉 [See the current plans and start the Growth conversation](https://closebot.com/plans?fpr=li87)
