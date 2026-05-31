# Subspace.money
Product Teardown
Subspace.money
Subscribe to anything, delivered in minutes — Subscriptions · Sharing · Rentals
Submitted for Vocallabs.ai · Subspace.money — Product Intern Assignment 2026
Company picked Subspace.money
Frameworks used Jobs-to-be-Done, 7Ps, SWOT (light), Porter's Five Forces (light)
Methodology Installed Android app, used website, ran 3 mock subscription flows, scanned Play Store
reviews & competitor apps.
TL;DR — the one-line thesis
Subspace has cracked the back-end of subscription life (auto-detection, group splits, marketplace) but the
front-end still sells itself as a wallet, not as the autonomous CFO for your recurring spend. The five
feedbacks below converge on one bet: lead with savings, not transactions. Every screen should answer:
"What did Subspace save me this month, and what is it killing next?"
Prioritisation logic (Impact × Effort, ranked top-down)
# Feedback Pillar Impact Effort Why now
1
Reframe home from wallet ® "Savings
Cockpit"
UX / Positioning High Low
Zero infra change, fixes
activation
2
Productise "Negotiate API" as a public hero
feature
Features / GTM High Med
Strongest moat is invisible to
users
3
Fix group-splits onboarding for the
non-Subspace friend
UX / Network
effects
High Low Kills viral loop today
4
Define a sharp ICP wedge: Gen-Z metro
renter (22-28)
GTM / ICP Med Low
Currently competing on 4
fronts at once
5
Collab layer: bundle with Jar, INDmoney,
Zepto
Collaborations Med Med
Cheaper than paid CAC;
defends vs. CRED
FEEDBACK #1 · UX / Positioning
The home screen sells transactions when it should sell savings
OBSERVED On app launch (Android v6.x, fresh install) the home tab shows a horizontal carousel of
bill-pay tiles — Electricity, DTH, Gas, FASTag, Mobile Recharge — visually
indistinguishable from PhonePe or Paytm. The auto-detected subscriptions sit two
scrolls down under a small "Your Subscriptions" header. A new user has no signal of
what makes Subspace different in the first 8 seconds.
PROBLEM Subspace's hardest-won asset is the auto-detection + Negotiate engine, not bill-pay
(which is a commoditised, sub-zero-margin race against PhonePe, GPay, CRED).
Burying it kills both activation ("why should I switch from PhonePe?") and retention (the
wow moment never fires). Play Store reviews from Mar–May 2026 repeatedly say
variants of "good app but I don't know what it does that my UPI app doesn't."
SHIP
INSTEAD
Replace the top fold with a Savings Cockpit: a single card showing (a) Rs. saved this
month via negotiations + cancelled subs, (b) the next subscription about to renew with a
one-tap "Negotiate / Cancel / Keep" action, and (c) a running annualised savings
counter. Push bill-pay tiles to a secondary "Pay" tab. Borrow the mental model from
Rocket Money (US) — they 10x'd retention by leading with "$X cancelled" not "pay your
bill."
TRADEOFF You lose some bill-pay GMV from impulse usage, and ops will push back because
bill-pay drives DAU. Counter: bill-pay is unprofitable per-txn anyway; savings framing
protects the 36.5 Cr ARR by making Subspace un-substitutable, not just another
payments rail.
FEEDBACK #2 · Features / GTM
The Negotiate API is the moat — and almost no user knows it
exists
OBSERVED The pitch deck and website mention "automated price negotiation" as a moat, but inside
the app there is no dedicated Negotiate surface. The behaviour is buried inside the
auto-renewal flow and surfaces only as a passive notification ("We renegotiated your
Hotstar plan, saved Rs.120"). On the landing page subspace.money, Negotiate is not in
the top nav and not in the App Store screenshot set.
PROBLEM A moat the user can't see is a moat the user can't tell their friends about. This kills two
things: (1) word-of-mouth — the single sharpest growth lever for a bootstrapped
consumer fintech, and (2) the narrative wedge against CRED, which owns the
"premium money" mind-space. Right now Subspace is doing the work of a
category-defining product but marketing like a utility.
SHIP
INSTEAD
Ship a standalone Negotiate tab with: (i) a public leaderboard of "Rs. saved this week
across all users" (anonymised), (ii) a per-service success rate ("Netflix negotiations
succeed 41% of the time, avg saving Rs.180"), (iii) a "Request a negotiation" CTA for
services not yet automated, which doubles as a demand signal for the ops team. Add a
shareable WhatsApp card: "Subspace just saved me Rs.2,340 this year — try it."
Launch with a PR moment: "India's first AI that negotiates your bills."
TRADEOFF Exposes success rates publicly, which can backfire when negotiations fail. Mitigate by
showing only aggregate stats, and by framing failed negotiations as a refund-style "we'll
keep trying" rather than a binary loss.
FEEDBACK #3 · UX / Network effects
Group splits break the moment your friend isn't on Subspace
OBSERVED Created a test group for "Netflix Premium Rs.649" with 3 phone numbers. Two friends
without the app received an SMS link that opened a plain web page asking them to
install the app, sign up with OTP, complete KYC-lite, and only then could they accept
the split. Two of two friends dropped off. In Splitwise the same flow takes one tap and
no install.
PROBLEM Group sharing is explicitly called out as a network-effect moat ("gets stickier with more
users"). But the current flow taxes the inviter's social capital — they have to convince
friends to install an app just to pay them Rs.216. This caps the viral coefficient at well
under 1 and means every new group costs paid CAC instead of being free growth.
SHIP
INSTEAD
Build a guest-pay flow: invited friends land on a hosted page
(subspace.money/pay/xyz) where they can pay their share via UPI intent in one tap, no
install required. Capture their UPI handle silently, then trigger a smart re-engagement:
"You've paid 3 splits via Subspace this month — install to auto-track." This converts the
payer first, account second. Splitwise + Cred Pay both prove the pattern works.
TRADEOFF Guest payers don't show up in MAU, which dents a vanity metric the team may be
reporting to advisors. Worth it: viral coefficient > MAU theatre, and the install conversion
from a warm "already paid 3 times" user is materially higher than a cold SMS install.
FEEDBACK #4 · GTM / ICP
The ICP is everyone, which means it is no one
OBSERVED The website, App Store copy, and in-app onboarding pitch four distinct audiences
simultaneously: families splitting bills, Gen-Z subscribers, small-business owners
tracking SaaS spend, and gift-card buyers. The onboarding asks zero qualifying
questions — the same home screen ships to a 19-year-old college student and a
42-year-old parent.
PROBLEM For a bootstrapped company with finite eng and marketing budget, fighting on four
fronts means losing on all four. Each ICP has a different willingness-to-pay, a different
killer feature, and a different competitor (Splitwise for families, CRED for Gen-Z, Zoho
Subscriptions for SMB, Amazon for gift cards). The current product is a 7/10 for all of
them and a 10/10 for none.
SHIP
INSTEAD
Pick a wedge ICP for the next 4 quarters: metro Gen-Z renters, 22-28, 4-6 active
subscriptions, splits rent + OTT with flatmates. Re-skin onboarding around this
persona ("Track your OTT + flatmate splits in one place"), build 3 features only they
care about (flatmate-rent auto-split via UPI mandate, OTT plan-swap suggestions,
study-discount detection), and measure wedge NPS separately. Expand only after
wedge retention > 40% D30.
TRADEOFF Risks alienating existing family/SMB users who already pay. Mitigate by keeping
current features live but stopping all new investment in non-wedge surfaces. Classic
Crossing-the-Chasm move — picking a beachhead is how bootstrapped companies
beat funded ones.
FEEDBACK #5 · Potential Collaborations
There is no collaboration layer — and that's a defence problem,
not just a growth one
OBSERVED Subspace today is a closed island: no public partner integrations beyond payment rails.
Meanwhile CRED is bundling with Swiggy/Zepto/Rentomojo, INDmoney is integrating
with US brokerages, and Jar is co-marketing with gold retailers. On the website's
"Partners" page there are payment processors only — no consumer brands, no fintech
complements.
PROBLEM Without partner bundling, Subspace pays full CAC for every user and has no lock-in
beyond the product itself. When CRED inevitably launches subscription tracking (they
have the data and the brand), Subspace's only defence is product depth — which takes
18 months — or distribution depth, which can be built in 3 months via the right collabs.
SHIP
INSTEAD
Ship 3 collabs in the next 2 quarters: (1) Jar — "round-up your subscription savings into
gold" (their users are the same Gen-Z wedge, zero overlap in product), (2)
Zepto/Blinkit — surface grocery subscriptions inside Subspace's marketplace with a
cashback split, (3) INDmoney — co-branded "Your money OS" bundle,
cross-promoting in each other's apps. Use Negotiate-as-a-feature as the wedge:
"Powered by Subspace Negotiate" inside partner apps, like Twilio-for-bills.
TRADEOFF Each collab is BD-heavy and slows core product velocity. Counter: a single Jar
integration done well can deliver more installs than 3 months of paid Meta ads at
current CAC — and it's defensible because the partner won't integrate with two
subscription apps.
What I'd do in my first 30 days as the intern
Week 1 — Ship the Savings Cockpit home-screen prototype in Figma, instrument current home with funnel
events (today there is no clear activation metric exposed in the app's debug menu), and pull 60 days of Play
Store + Reddit reviews into a tagged spreadsheet to ground every subsequent decision in real user voice
rather than my own opinions.
Week 2 — A/B test the guest-pay flow for group splits on 10% of new groups. Hypothesis: payer-conversion
rises from ~25% to >65%, with downstream installer-conversion of 18-22% from warm payers.
Week 3 — Draft the Negotiate public-page spec + BD one-pager for the Jar collab. Negotiate launch needs
the marketing team; Jar needs founder-to-founder intro, which is faster.
Week 4 — Write the ICP wedge memo with data: which cohort has the highest D30, lowest CAC, highest
ARPU. Defend or kill the Gen-Z-renter hypothesis with numbers, not vibes.
What I did NOT cover (and why)
I deliberately skipped pricing strategy (Subspace Plus tier) — I don't have enough cohort data from outside to make a
non-generic recommendation, and a wrong pricing call destroys ARR faster than any UX bug. I also skipped the "add
gamification" / "add dark mode" class of feedback because they fail the assignment's bar: real, specific, non-obvious.
Sources & method
Subspace.money website (May 2026), Subspace Android app v6.x (fresh install, used over 5 days, 3 real subscription
flows + 1 group split), Google Play Store reviews (Mar–May 2026, ~120 reviews sampled), publicly reported FY25 ARR
figure (Rs.36.5 Cr), competitor walk-throughs: CRED, PhonePe, Splitwise, Rocket Money (US benchmark), Jar,
INDmoney. No internal data was used or assumed.
