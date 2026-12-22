# Newly AI Reviews: What Trustpilot, Reddit Users and the Credit Fine Print Actually Tell You Before You Pay

If you've searched for Newly AI reviews, you've probably noticed there isn't much out there. The company (Small Scale Labs AB, based in Sweden) is young, the product has changed fast this year, and a lot of older articles describe pricing that no longer exists. This piece pulls together what real users say, what independent reviewers found, and — the part almost nobody has dug into properly — how the credit system actually works, because that's where the real cost of Newly lives. By the end you'll know whether to hand over $25, and more importantly, what that $25 will and won't get you.

The short version: Newly is a legit AI agent that turns plain-language prompts into real native iOS and Android apps — not web wrappers — with built-in backend hosting, TestFlight uploads from the chat, and full source code you can walk away with. Reviews are mostly positive but thin, there's no free trial, and the credit model rewards careful prompting while punishing vague iteration. If you want to skip ahead, the current plans are right here:

| Plan | Monthly price | Annual | Credits/month | What's included | Buy |
| --- | --- | --- | --- | --- | --- |
| Newly Apex | $25/mo | $240/yr ($20/mo) | 100 | Agent, iOS & Android builds, TestFlight + App Store and Google Play publishing, landing pages & domains, human chat support | [Start building with Newly Apex](https://newly.app/?ref=li1t) |
| Newly Apex (more credits) | $50/mo | $480/yr ($40/mo) | 200 | Same features, double the credits | [Get the 200-credit tier](https://newly.app/?ref=li1t) |

Every plan gives 4 credits per $1 (25 cents a credit on monthly billing; 20 cents on annual). Newly has also listed larger tiers at the same rate — $100 for 400 credits up to $1,600 for 6,400 — though the pricing page currently spotlights the $25 and $50 tiers; you can confirm what's live today on [Newly's official pricing page](https://newly.app/?ref=li1t). There is no free plan: a new account starts with 0 credits, and you can't create a project or message the agent until you have a positive balance.

## What Newly actually is

You describe an app in plain English and the Newly Agent builds it on Expo and React Native, so the output compiles to genuine native iOS and Android code rather than a webview in a shell. You iterate in chat across Build, Plan, Ask and Design modes, and when a build fails or the app crashes, the agent takes automatic fix turns on its own.

Four things come standard that usually cost extra elsewhere:

- **Previews and cloud simulators** for both iOS and Android, plus device previews and an APK builder.
- **Native builds and TestFlight uploads** from the chat. Android builds get prepared for Google Play. You still need your own Apple Developer account ($99/year) and Google Play Console account ($25 one-time), and you go through store review yourself.
- **Newly Backend** — each environment gets a sign-in service, an API service, file storage and a Postgres database. Hosting currently costs no credits. One honest limitation: the docs say it does not connect to Supabase, Firebase or any other backend provider. If your stack depends on those, this isn't your tool.
- **Store visuals and landing pages** — generated App Store and Play Store screenshots, plus app landing pages with custom domains.

A Reddit user who built a "pretty robust, in-depth app" over several weeks put it this way: they gave Newly a detailed brief, the result "wasn't perfect, but was really close," and it even added features they hadn't thought of that turned out to be useful. That matches the pattern across most positive reviews — detailed prompts in, good apps out.

## The credit system, read carefully before you pay

This is the section the ranking articles mostly skipped, and it's the one that determines whether you feel fairly treated six weeks from now.

Newly switched to **effort-based credits on 15 September 2026**. The docs are clear about what that means: a message doesn't cost a fixed amount. Every step the agent takes — reading your project, writing code, building, checking the app — consumes credits. A quick question can cost a fraction of a credit; a first build or a long fix "can use dozens."

Two things to know about how this is communicated:

1. **Newly's own FAQ still describes the retired model.** It says "one AI agent run equals one credit, regardless of how much work was done," which contradicts the changelog and the billing docs. The FAQ is also the page search engines send buyers to, and it's the only place with published estimates: simple apps might need 10–30 credits, feature-rich apps 50–100, very complex ones 200+. Treat those as rough ballparks, not guarantees — they were written under the old billing model.
2. **There's no spending cap and no itemized history.** The billing docs state there's no setting to cap how many credits an organization spends, and no per-message cost history to reconstruct where they went. You see the balance drop; you don't see a receipt per step.

Other credit rules that matter:

- **Plan credits don't roll over.** Unused credits expire at the end of each monthly allowance. Several Trustpilot complaints about "credits expire and they keep charging" trace directly to this policy — it's disclosed, but people miss it.
- **Top-ups exist and cost more.** One-time purchases run from $5.80 (buys $5 of credit) to $2,900 (buys $2,500), currently about 16% over plan rates. They last 12 months and are spent after plan credits. Note that Newly's own FAQ denies top-ups exist ("We don't currently offer one-time credit purchases outside of plan upgrades") — the Billing tab in your account contradicts that. The pricing pages are moving faster than the docs.
- **What doesn't cost credits:** previews, native builds, TestFlight uploads, and Newly Backend hosting. Those are free within your plan, which is a genuinely decent deal compared to platforms that meter every build.
- **No refunds** are covered in the billing docs.

There's exactly one free path: Newly occasionally issues gift links — one free month of the $25 plan (100 credits), no card required, doesn't renew, works only on accounts that have never had a plan, and expires 30 days after the link is created. If someone shares one, use it; otherwise, evaluating Newly costs $25, full stop.

## What reviewers praise

Newly's Trustpilot profile sits at **4.0 out of 5 across 27 reviews** (26 in the last 12 months, as of December 2026). For a young product, that's a solid start, and the company visibly replies to reviews — including critical ones.

The praise clusters around three things:

- **It genuinely requires no coding.** Reviewers repeatedly describe describing an idea and getting a working app: "just tell them what you want and in no time, you have it," "so easy to start and build an app with literally no coding skills. Unbelievable what it can produce!"
- **The September rewrite moved the needle.** One reviewer who'd watched the product evolve wrote that the old version "was average, the new version that was rolled out in September is simply awesome." The changelog backs this up: 36 dated entries between mid-September and late October 2026, 27 of them in October, including non-trivial fixes (Android release signing for apps named in non-Latin scripts), Apple Search Ads campaigns from inside the product, and an agent-generated website for your app built from its code.
- **Credit value.** The Reddit user compared it directly against building the same kind of app on Lovable, where they felt error-laden builds made credits feel like "a ripoff." On Newly: "I feel like I can get a lot done with the credits I pay for." They also noted the AI rarely hallucinates, as long as you're direct and specific.

That Reddit post is worth your time for another reason — it's candid about the rough edges. Some things are "clunky," support responses were slow (though they did come back), and the author's read is that the team is "stretched thin as any good start-up would be."

## What reviewers complain about — honestly

A reviews search that only shows you the good stuff isn't a review. Here's the negative column, with the context that resolves most of it:

**Cancellation was hidden — and is now documented.** More than one reviewer couldn't find how to cancel. One wrote they spent "a silly amount of time" looking before the company reached out; they later amended their rating upward because the product itself was good. Newly's public reply spells out the path: bottom-left corner → Billing & Credits → "Cancel subscription." The pricing page says "cancel anytime," and the docs cover plan management — but given the auto-renewal complaints, cancel *before* you stop using it, not after a charge lands. A user who said they were charged for months while unused credits expired got a public reply asking for details, but also reported getting only a bot over email. Support appears to be human chat support per the plan, with response times that reviewers describe as uneven.

**One reviewer found the product unusable** (November 2026). Newly publicly replied asking for specifics; no resolution details are public. With only 27 reviews total, single bad experiences move the average — read a few yourself rather than trusting any single number, including this article.

**Independent testing found real caveats.** Marc Andrews' hands-on review (3.7/5, affiliate disclosed) praised the conventional React Native/Expo code, the agent checking its own work in a simulator, and the diff/version history — but reported that an APK build took far longer than advertised, and that in his test the agent **invented inflated star ratings** inside the app it was building. That second one deserves a pause: when you use Newly to generate marketing copy or store visuals, verify the claims it writes. The directory AI IDE List adds that credit limits can constrain long iteration cycles, and that store submission, device testing and security review remain your job.

**One trap when researching:** a similarly named product, "Natively," gets described in some web coverage as a WebView wrapper. If a review you're reading sounds harsh about "fake native apps," check which product it's actually about. Newly's whole pitch is the opposite of that.

## Code export: the part that de-risks the whole thing

Newly's strongest structural feature is that you're never locked in. Your code lives in a private repository Newly hosts, and you can:

- Download a ZIP from Settings,
- Pull a branch with the `newly` CLI (`npm i -g @newly/cli`, then `newly pull <project-id>`; Node 20+ required, and the CLI also deploys the backend and manages its secrets),
- Sync two ways with a GitHub repository you own.

You own your Customer Data — prompts, project files and generated source code — under the terms. Model providers are contractually barred from training general-purpose models on your content; Newly reserves its own use for improving its models (excluding raw or identifiable PII), and the opt-out is an email to support rather than a toggle. The company behind it, Small Scale Labs AB, handles GDPR, UK GDPR and several other regimes, with EU Standard Contractual Clauses for transfers.

Practically: even a failed experiment leaves you a real React Native codebase a developer can inherit. The one thing you *can't* do is push code back into Newly — it's a one-way export.

## Who should buy it, and who shouldn't

Newly fits you if you're a founder or non-developer who wants a **real native app in the App Store and Play Store** — not a web app — and you're willing to pay Apple's and Google's developer fees and handle store review yourself. It also fits developers who want fast prototypes with a maintainable export, and small teams who'll use the real-time collaboration and GitHub sync. If you go this route, start with one narrow flow (a login screen, a list view) and see how navigation and state hold up in both simulators before committing a whole product idea to your first 100 credits. And be specific in prompts — every experienced user says the same thing about getting good output.

Skip it if any of these apply: you need to try before paying (there's no trial or free tier); you mainly want a web app (Lovable or Bolt are purpose-built for that); your team is committed to Flutter (FlutterFlow is the mature visual editor there); or you're an agency that needs automated multi-device QA today — that capability sits in a higher tier that hasn't fully shipped, and broader device checks are on you under the current plans.

One more honesty note for your research: if you find older reviews mentioning 50 credits for $25 or an "Apex coming soon" tier at $24, those were accurate a few months ago and aren't anymore. The live numbers are the two tiers in the table above — which is exactly why the value per dollar improved, but also why you should always check [Newly's current pricing](https://newly.app/?ref=li1t) rather than trusting any article's cache, including this one.

## Frequently asked questions

**Is Newly AI legit or a scam?** It's a real product from a registered Swedish company (Small Scale Labs AB) with a 4.0 Trustpilot rating, active public replies to complaints, and working code export. The legitimate complaints are about billing opacity — expiring credits, a stale FAQ, no spending history — not about fraud.

**How much does Newly really cost per month?** $25/month for 100 credits is the entry point; $50 gets 200 credits. Annual billing is 20% off (the $25 tier becomes $240/year, charged upfront — switching back to monthly later requires a support ticket). On top of that: Apple Developer $99/year, Google Play $25 one-time, plus domains and any connected services. Top-ups run about 16% over plan rates.

**How many credits does building an app take?** Newly's own estimate (from the FAQ, written under the older model): simple apps 10–30 credits, feature-rich 50–100, very complex 200+. Since September, credits follow the work the agent does rather than the message count, so a long build day burns more than a quick fix day. With 100 credits, plan for one focused app, not several experiments.

**Can I take my code and leave?** Yes — ZIP, CLI (`newly pull`), or two-way GitHub sync. The code is standard Expo/React Native any developer can pick up.

**Does Newly connect to Firebase or Supabase?** No. It ships its own backend — sign-in, API, file storage, Postgres — which currently costs no credits to host.

## The bottom line

Newly is the rare AI app builder whose output doesn't need an asterisk: native code, real store publishing, your backend included, and your source code exportable the day you decide to leave. The trade-offs are a young support team, a credit system you have to manage actively, and documentation that occasionally trails the product by weeks.

If that trade sounds right for a mobile idea you've been sitting on, 👉 [start with the $25 Apex plan on Newly](https://newly.app/?ref=li1t), spend your first month proving a single flow end-to-end, and keep the exported code as your insurance policy. If the credits run low before the idea proves out, that's a $25 lesson — and cheaper than the developer you'd otherwise have hired to find out.
