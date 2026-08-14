# Strategy, Risks & What We're Missing

This document is the answer to *"tell me what we haven't thought of."* It's ordered
by how likely each item is to kill the company.

---

## 1. The uncomfortable finding

The concept as described — live heat map of nightlife, stories per venue, promos,
friends — has been built, shipped, and is currently live in at least eight apps
(see [Competitive Landscape §1](02-competitive-landscape.md#1-direct-competitors--apps-doing-our-exact-thing)).

None of them won. They didn't lose on features. They lost because **a map with no
people on it is an empty map**, and an empty map is a worse first impression than no
app at all — it teaches the user in three seconds that the product doesn't work, and
they never open it again.

So the plan cannot be "build the features well." It has to be "solve density."

---

## 2. The strategic reframe

**Proposed shift, for discussion:**

> Vibe is not a heat map company. It's a **group decision** company. The heat map is
> the surface that makes deciding feel urgent and social.

Why this matters practically — it changes three things:

1. **What we build first.** Group plans move from "long term" to near-core. The Plan
   object (place + time + people) becomes the unit the whole app revolves around.
2. **What we measure.** Not DAU — *plans created with ≥3 participants*. A solo user
   staring at a map is a churned user in two weeks. A user in a group thread is
   retained by their friends.
3. **How we beat the eight competitors.** They're all in a features race on the map.
   The map is commodity. The group loop is not, and it's the part that creates
   switching costs — you can leave an app, but you can't leave the app your friends
   plan in.

The heat map still matters enormously — it's what makes the app feel alive and it's
the reason to open at 6pm. But it's the hook, not the retention.

---

## 3. The cold-start problem (the only problem)

Every competitor died here. Concretely: Lower East Side on a Saturday has maybe
15,000–25,000 people out. At 200 users the map is empty. At 5,000 it's electric.

### Density math
Target: **3–5% of the going-out population of a single neighborhood.**
For the LES on a weekend that's roughly **500–1,200 active users — in one
neighborhood.** That's achievable in a semester of hard local work. "Launch in
New York" is not achievable and guarantees an empty map everywhere.

> **Launch one neighborhood, on the three nights that matter.**
> Lower East Side. Thursday, Friday, Saturday. That's the whole launch.
>
> Being *the* app on Ludlow Street beats being a ghost town across five boroughs.
> Geographic expansion is the reward for density, never the strategy for getting it.

### Three-layer supply — the map is never empty

**Layer 0 — Base data (day one, zero users).**
Every venue exists with real metadata, hours, photos, and daypart structure from the
moment we launch. Sourced free from **Foursquare OS Places** (100M+ POIs, 22
attributes, monthly refresh, **Apache 2.0 — free for commercial use**), cross-checked
against **Overture Maps Places** (~64M). This also satisfies the canonical-venue
requirement from day one at zero cost.
*This is a genuinely material finding: the venue database is a solved, free problem.*

**Layer 1 — Seeded signal (pre-density).**
The map shows *something* real before we have users:
- Venue-published schedules, events, and promos (we onboard venues before consumers)
- Public ticketing feeds — Dice, Posh, Eventbrite — as event-driven heat
- Editorial/curated picks for the launch neighborhood
- **Weather** — a free, genuinely predictive signal for nightlife behavior
- Historical day-of-week/hour baselines

Note: Google's Popular Times is **not licensable** through the Places API, so it
cannot be part of this layer. Scraping it is a legal and reliability risk we should
not take.

**Layer 2 — First-party intent (post-density).**
Real intent progressively takes over as the dominant signal, per-neighborhood, once
it clears a confidence threshold. The transition should be automatic and per-cell,
not a global switch.

> **Hard rule: never fake users.** IRL claimed 20M users, ~95% fake, and the company
> died. Seeded *venue* and *event* data is honest supply. Fake *people* is fraud, it
> is the single most tempting shortcut in this category, and it is unrecoverable when
> discovered. Sponsored and seeded content must be visually labeled as such.

### The empty-venue state
Even at density, most venues have no story most nights. A blank venue page reads as
"dead venue." Fallbacks, in order: venue-posted content → best clip from the last 7
nights (clearly timestamped) → venue photos + tonight's forecast. Never render an
empty page.

---

## 4. Safety & privacy — the existential risk

**Broadcasting where a person will be tonight is the highest-risk primitive in
consumer social.** It is a stalking and domestic-violence vector. Get this wrong once
and it is a front-page story, an App Store removal, and the end of the company.

Zenly — beloved, tens of millions of users — was shut down partly because
location-social is relentlessly expensive and risky to operate. We should assume the
same burden.

**Non-negotiable defaults:**

| Rule | Detail |
|---|---|
| No live location, ever | We share *declared intent for a time window*, never a continuous position. This is a much smaller blast radius and should be a public, loud differentiator. |
| Precision by relationship | Public/strangers see **neighborhood-level** aggregate only. **Venue-level** intent is visible only to mutual friends. |
| k-anonymity on the heat map | Never render a cell with fewer than **k = 5** contributors. Protects users *and* avoids a map that looks broken at low density. |
| Ghost mode | One tap, prominent, no penalty, no "your friends will be notified." |
| Mutual-consent friends only | No one-way following in v1. Asymmetric follow + location intent is a problem we don't need. |
| Retention limits | Intent data expires in 24h. Stories expire in 24h. We do not build a permanent movement history — and we say so. |
| Age gating | 18+ minimum; 21+ for any alcohol promo surface. Minors must not be in this product. |
| Block = total erasure | Blocked users see nothing, including aggregate cells the blocker contributes to. |

**Privacy as positioning.** "We never share your live location — only where you're
thinking of going, only with friends you chose, and it disappears at 4am" is a
genuinely strong marketing message in a post-Zenly world, and it distinguishes us
from Snap Map by design rather than by accident.

---

## 5. Integrity — the map must not lie

The moment venues can pay us, they have an incentive to fake the signal. If the heat
map can be gamed, it stops being true, and the instant users notice, we're finished.

- **Geofence-verify** all story posts and arrivals — inside the venue polygon, within
  a plausible time window
- **Rate-limit** intent per user per night; one person cannot flood a venue
- **Trust-weight** accounts by history; new accounts contribute little signal
- **Device/account integrity** checks against farms
- **Decay** everything — stale signal must fall out of the score fast
- **Paid placement never alters the VibeScore.** Sponsorship changes *presentation*
  (badge, sort position, highlight) and is always visibly labeled. The heat itself is
  never for sale. Publish this as policy.
- **Venue dispute path** — venues need a way to flag content misrepresenting them,
  with a real SLA. Without it we'll lose the merchant relationships we depend on.

## 6. Content moderation

Video from bars at 1am contains fights, nudity, drug use, and people who did not
consent to being filmed. This is not hypothetical; it is the median Saturday.

- Automated screening on upload (nudity, violence, CSAM hash-matching — the latter is
  legally mandatory)
- In-story report, one tap, with fast human review during peak hours (Thu–Sat,
  9pm–3am — moderation staffing must match nightlife hours, which is an operational
  cost most plans forget)
- Venue-initiated takedown
- **Removal of a person from a clip on request** — a bystander who didn't consent has
  a legitimate claim, and in some jurisdictions a legal one

Budget for this as an ongoing operating cost, not a feature.

---

## 7. Legal & regulatory

| Issue | Detail |
|---|---|
| **Happy hour bans** | 7 states prohibit drink specials/advertising: **AK, MA, NC, OK, RI, UT, VT**. IL allows with limits (4h/day, 15h/week). The promo engine must be jurisdiction-aware from day one. NYC is clear — this doesn't block launch. |
| **Dram shop liability** | Driving traffic to venues that over-serve creates exposure. Don't promote "unlimited"/"bottomless" offers. Get counsel before the promo rail ships. |
| **The name "Vibe"** | ⚠️ **Highest-probability unforced error in this plan.** "Vibe" is extremely generic and heavily encumbered — existing marks in media (Vibe magazine) and multiple apps. Trademark clearance should happen *now*, before any spend on brand, domain, or App Store listing. Have a compound fallback ready (VibeCheck, OnVibe, Vibe Map). Rebranding after launch costs an order of magnitude more than clearing it this week. |
| **Contact sync** | Upload hashed identifiers only; never store non-user contacts. GDPR/CCPA exposure and an App Store review flashpoint. |
| **Right of publicity** | Filming identifiable people in venues, especially for the marketing series — get releases. |
| **App Store 4.3 (spam)** | With eight similar apps live, a thin clone risks rejection. The differentiated features are also a review-survival requirement. |

---

## 8. Things missing from the original concept

Ordered by value. These are additions, not corrections.

1. **The time scrubber.** The map should be a timeline, not a snapshot — drag from
   8pm to 2am and watch the forecast. This directly delivers the Google-Maps-traffic
   analogy and no competitor has it. *Possibly our single best differentiator.*
2. **Vibe taxonomy beyond "busy."** Busy ≠ good. A packed sports bar and a packed
   techno club are opposite answers to "what's the vibe." Need explicit vocabulary —
   energy (dead / chill / buzzing / packed / line out the door) and genre (dive,
   date spot, dancing, sports, rooftop, queer, live music). **Google already owns
   "busy"; we should own "what kind."**
3. **Line / wait / cover.** The most-asked, least-served question in nightlife.
4. **Verified arrival vs. flake rate.** Declared intent ≠ attendance. Tracking the
   gap keeps forecasts honest and triggers promo redemption.
5. **The out-of-app share artifact.** Every share must render usefully for someone
   without the app. This *is* the growth loop.
6. **Post-night, 1am–3am.** Where's still open, where's the after-spot, how do we get
   home. Nobody owns 2am. High-intent, low-competition, and we're already open.
7. **Solo / new-in-town mode.** Someone who just moved has no friend graph and is our
   most motivated user. Currently the product gives them nothing. Big segment.
8. **Women's experience as a first-class design input.** In practice women
   disproportionately drive group venue decisions in nightlife — win them and you win
   the group. That means safety features, "is it well-lit / is there a line outside /
   is the crowd mixed" signals, and no stranger-DM surface. Underserved by every
   competitor.
9. **Accessibility.** Step-free entry, accessible restrooms. Trivially cheap to store
   in venue metadata, deeply loyalty-building, nobody does it.
10. **Weather integration.** Free, public, and genuinely predictive of nightlife
    behavior. Improves the forecast on day one.
11. **The morning-after loop.** A "last night" recap — your clips, where you went,
    your friends' clips. Retention hook on Sunday, the day the app is otherwise dead,
    and a natural re-engagement notification that isn't spam.
12. **Venue self-serve onboarding.** If a venue has to talk to sales to claim a page,
    supply won't scale past the founders' personal network.

---

## 9. Top risks, ranked

| # | Risk | Severity | Mitigation |
|---|---|---|---|
| 1 | **Cold start / empty map** | Fatal | One neighborhood, three-layer supply, 3–5% density gate before expansion |
| 2 | **Safety incident** | Fatal | No live location, neighborhood-precision default, mutual-consent graph, ghost mode |
| 3 | **No retention after novelty** | Fatal | Group plans as core, morning-after loop, line/cover as in-venue reason to open |
| 4 | **Gamed heat map** | Severe | Geofencing, trust weights, paid never alters score |
| 5 | **Moderation failure** | Severe | Automated screening + human review staffed to nightlife hours |
| 6 | **Trademark on "Vibe"** | High / cheap to fix | Clearance search this week, fallback name ready |
| 7 | **Venue supply doesn't scale** | High | Self-serve onboarding; the dashboard is the sales pitch |
| 8 | **Promo legal exposure** | Moderate | Jurisdiction-aware engine, counsel before launch |
| 9 | **Snap/Instagram ships it** | Moderate | Both structurally decline merchant tooling; move fast on the venue relationship |

---

## 10. The open question worth deciding first

**Is the wedge the map or the group?**

The concept as described leads with the map and treats group chat as a later add.
The competitive evidence argues the opposite: eight companies have led with the map
and none broke out, while Partiful grew 400% YoY leading with coordination.

This is a genuine fork with real consequences for what gets built in the first three
months. The roadmap in this repo assumes **"map as hook, group as retention"** — but
that's an assumption we should confirm deliberately rather than inherit by default.
