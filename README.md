# CloseBot Agency Plan: What $397/Month Buys, How the $0.012-per-Message Rebill Works, and When Business Is the Cheaper Choice

The CloseBot Agency plan costs **$397 a month**, plus **$0.012 per message response**, and both the message cost and your clients' seats and storage can be rebilled at whatever markup you set through Stripe. It exists for agencies running AI appointment setters across many client accounts under their own brand. If you only run agents for your own company, a Business plan does the same qualification and booking work for less, and the Agency premium buys you reselling, not better AI.

Below: every plan CloseBot currently lists, the rebilling setup step by step, what 5,000 or 20,000 client messages actually cost you, and the five things that trip people up after they pay.

> **Quick pick:** one company, one CRM → Business. Several clients paying you monthly and you want the portal in your logo → Agency at $397/mo, 7-day trial, month to month, no contract. 👉 [Start the 7-day Agency trial](https://app.closebot.com/a?fpr=li87)

## All CloseBot plans side by side

CloseBot's plans page and its help documentation don't agree on every number, so the price column below shows what each source says rather than picking a winner. The Business entry price in particular has three versions floating around right now.

| Plan | Who it's for | Price | Billing | Get it |
| --- | --- | --- | --- | --- |
| Free | Testing the agent builder, very low lead volume | $0, 100 AI replies/mo | Forever free under the cap | [Open a free account](https://app.closebot.com/a?fpr=li87) |
| Business, Core (1 Job Flow) | One company, single offer | $64/mo on the plans page; a September 2026 CloseBot post says $97/mo, or $81/mo billed yearly | Monthly or yearly | [Compare Business tiers](https://app.closebot.com/a?fpr=li87) |
| Business (3 Job Flows) | One company, a few offers or brands | $197/mo | Monthly | [See the 3-flow tier](https://app.closebot.com/a?fpr=li87) |
| Business (10 Job Flows) | Multi-location or multi-service | $297/mo | Monthly | [See the 10-flow tier](https://app.closebot.com/a?fpr=li87) |
| Business (Unlimited Job Flows) | Heavy internal use | $397/mo | Monthly | [See the unlimited Business tier](https://app.closebot.com/a?fpr=li87) |
| **Agency** | Agencies building and reselling setters for clients | **$397/mo + $0.012/message** | Monthly | [View the Agency plan](https://app.closebot.com/a?fpr=li87) |
| Growth | SLA, HIPAA, quarterly audits, high volume | Custom quote | Contract | [Ask about Growth pricing](https://app.closebot.com/a?fpr=li87) |

The usage side is where the plans really diverge, and where most of the fine print lives:

|  | Free | Business | Agency |
| --- | --- | --- | --- |
| Message responses | 100 included, then $0.08/message | 500 included per the help docs; the plans page advertises up to 100k AI replies on Core | $0.012/message, deducted from your wallet, rebillable |
| User seats | 1, no way to add | 1 included, $5 per extra user (the Core card says unlimited seats) | Latest docs: CloseBot charges you nothing for seats, you can bill clients |
| Knowledge storage | 1 MB, fixed | 1 MB included, add-on storage $0.10–$3.00 per MB/month | Latest docs: free to you, worth rebilling to clients |

Two numbers you'll see quoted elsewhere are out of date. Older CloseBot documentation listed the Agency message rate at **$0.006** and charged agencies for seats and storage. The current rate is **$0.012 per message**, and the October 2026 rebilling guide states plainly that seats and storage cost the agency nothing. If a review or a YouTube video quotes $0.006, it's working from the April 2026 docs.

## What the $397 actually includes

Unlimited AI agents, unlimited sources (client accounts), the white-label client portal, the $499 pro template library, Stripe rebilling, and a 7-day trial before the first charge. Agents work on text channels in 40+ languages: they reply to new CRM leads, qualify them, handle objections, follow up and book meetings. There's no voice and no cold outbound, and CloseBot doesn't sell you contact data.

Two additions since the spring are worth knowing if you run a technical stack. CloseBot exposes a REST API that can do anything the app does, and since October 21, 2026 it runs an MCP server, so Claude, ChatGPT or Codex can operate your account directly. Neither costs extra on any plan.

The Growth tier sits above Agency and isn't self-serve. It adds HIPAA compliance, quarterly audits, a 99.998% priority uptime commitment, advanced analytics, priority support and 50+ templates, priced per quote with a contract. Agencies handling healthcare clients usually end up there, and everyone else can ignore it.

## How rebilling works, step by step

This is the part the plan is named after and the part most write-ups skip. Rebilling runs entirely through Stripe. If you can't use Stripe, CloseBot's own documentation says you'll be tracking client usage in the dashboard and invoicing off-platform, which defeats most of the point.

1. **Connect Stripe.** Go to Account Settings → Agency → Rebilling, connect your Stripe account, then flip the Enable Rebilling toggle. You can switch it off again whenever you want.
2. **Set your three markup rates.** Message responses, user seats and storage each get their own resale price. CloseBot's own example uses $0.02 per message, $100 per seat and $0.05 for storage, which tells you the intended margins are not subtle.
3. **Turn it on per client.** Open Sources, pick a source, click Rebill. You can create a new Stripe customer on the spot or attach an existing one, then enable rebilling for that account.
4. **Let the client add a card.** Either they log in and add a payment method plus an auto-reload amount for their wallet, or you click Generate Payment Method Link and send them a secure link. That second option matters if you don't want to hand out a seat just to collect money.
5. **Override rates per client if you need to.** Each source can carry its own markup, so your $297-a-month client and your $1,500-a-month client don't have to share a price list.

The money flow is two separate wallets. Your client tops up theirs, and that payment lands in your Stripe account. You top up yours, and that payment goes to CloseBot at wholesale. The gap is yours.

## The real cost at 5,000, 10,000 and 20,000 messages

The $397 subscription is fixed and not rebillable, so it comes out of your margin before anything else. Here's what the wholesale bill looks like at three volumes:

| Client messages/month | Subscription | Message cost at $0.012 | Total to CloseBot |
| --- | --- | --- | --- |
| 5,000 | $397 | $60 | **$457** |
| 10,000 | $397 | $120 | **$517** |
| 20,000 | $397 | $240 | **$637** |

Compare that to what you charge. CloseBot's pricing page calculator defaults to **$500 per client per month across 10 clients, or $5,000 a month**, and labels it as an average from polled CloseBot agencies. That's a marketing default, not a forecast, and it's gross billing rather than profit. It does show the shape of the business: the subscription is a small line item once you have several clients.

Do the margin arithmetic before you commit. At a $0.02 resale rate you keep $0.008 per message, so covering the $397 base fee on message markup alone takes roughly 49,600 messages a month. Seat and storage markup closes that gap much faster: ten clients at $100 per seat is $1,000 before a single message is sent. Agencies that treat seats as the profit center and messages as a pass-through tend to have an easier time explaining the invoice.

## Five things that bite after you pay

**Stripe only.** No Stripe account, no rebilling. There's no PayPal, no bank transfer, no manual invoice workflow inside the platform.

**No refunds.** CloseBot's terms exclude refunds on monthly plans, annual plans and wallet balances, except where law requires one. The 7-day trial on paid plans exists so you can test white-labeling and client rebilling before the first charge. Use it for that specifically, not for browsing templates.

**One message isn't always one message.** CloseBot counts a message as one segment, unless you're using the Agent Node with "unlimited potential" unlocked (many tools attached, unlimited instruction length). Then billing switches to tokens and a single reply can consume several segments. A third-party review puts the agency surcharge on unlocked Agent Node usage at 20%. If your agents are tool-heavy, model the token cost before quoting clients a per-message price.

**The Business entry price is genuinely unclear.** The plans page HTML still shows Core at $64/mo. A September 25, 2026 CloseBot post describes "the new Business plan" at $97/mo, and the yearly figure on the plans page ($970) works out to $81/mo, or ten months at $97. Third-party reviewers have flagged the contradiction directly. Check the checkout screen for your actual volume before you build a proposal around either number.

**Your CRM is a separate bill.** CloseBot runs natively on HubSpot and HighLevel, and you pay that platform independently. A HighLevel sub-account setup commonly runs $97/mo or more on its own.

## Who shouldn't buy the Agency plan

If you run one business with one calendar, the Agency plan is $397 for features you'll never open. Business at $197 or $297 covers multiple job flows for a single company, and the $64 Core tier handles a straightforward qualify-and-book setup.

If you have two or three small clients and no intention of white-labeling, the math is tighter than the marketing suggests. Three clients at $500 each is $1,500 gross, minus $397, minus message costs, minus your time. That can work. It just isn't the $10k-per-client figure CloseBot quotes as an outlier on its own FAQ page.

If your leads arrive as Instagram comments, WhatsApp messages or voice calls, CloseBot isn't the tool. It handles text conversations on CRM leads.

## How it stacks up against the obvious alternatives

GoHighLevel's built-in Conversation AI is already inside the CRM most CloseBot agencies use, billed per use or through AI Employee at $50/mo per sub-account for 1,000 responses. It's cheaper and it's one less login. What it doesn't give you is a separate white-label portal with Stripe rebilling, which is the specific thing the Agency plan sells. A Reddit user in r/automation put the tradeoff bluntly, calling CloseBot "way better than GHL chat AI" for conversational booking and rescheduling.

Voiceflow's Pro plan was last published at $60/mo and covers chat, phone and SMS for customer service. 11x starts at $2,417/mo billed annually for its chat agent. Artisan starts at $280/mo at its last readable self-serve pricing. None of them are built around reselling usage to your own clients, so they solve a different problem.

## FAQ

**What's the difference between the Agency and Business plans?**
Business is for companies running agents on their own leads. Agency adds rebilling, the white-label client portal and unlimited sources and agents for client work, at $397/mo plus $0.012 per message. Upgrading from Business to Agency is a plan change, and Business accounts don't see the rebilling or white-label settings at all.

**How much can I mark up?**
Whatever you want, per item, per client. CloseBot's documentation uses $0.02 per message against a $0.012 cost, $100 per seat against a $0 cost, and $0.05 for storage against a $0 cost. Nothing in the platform caps your rate.

**Can I bill a client without giving them a seat?**
Yes. Generate Payment Method Link creates a secure link for their card details, so they can fund a wallet without logging into a portal.

**Is there a trial?**
Seven days on every paid plan, including Agency. You can test white-labeling, client rebilling and the full template library before the first charge.

**Can I get a refund?**
No, not on plans or wallet balances, except where the law requires it.

**Can I use my own AI provider key?**
No. CloseBot's FAQ states it doesn't allow bring-your-own-key for security and compliance reasons, and you can't offset token costs that way.

## Before you click buy

Pick by client count, not by features. One company, one CRM → Business, and start at the lowest Job Flow tier that covers your offers. Multiple clients paying you monthly, with a portal that carries your logo → Agency, because the rebilling and white-label layer is the entire product at that price. Testing whether the agent can hold a booking conversation at all → the free plan, which needs no card.

Two things to confirm on the checkout screen before you commit: the current Business entry price, since $64, $81 and $97 all appear in CloseBot's own materials, and that your Stripe account is ready to connect, because rebilling doesn't work without it.

👉 [Start the 7-day Agency trial and check the current price at checkout](https://app.closebot.com/a?fpr=li87)
