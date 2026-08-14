# Vibe — Product Spec

## 1. The problem

A group of friends, 6pm on a Friday. Someone asks "what are we doing tonight?"
Forty-five minutes of group chat later, they either default to the same bar as last
week or the plan collapses entirely.

The failure is not a lack of information. It's that all available information is
**backward-looking** (reviews, ratings, "top 10" lists) or **lagging**
(Google's busyness bar, delayed by up to an hour and reflecting only who's already
inside). Nothing tells you where the night is *heading*, and nothing helps a group
of five people converge on an answer.

## 2. What we're building

A live map of a city's going-out energy, driven by **declared forward intent** —
people tapping "I'm going" *before* they go — layered with venue-native video
stories, promos, and a group decision loop.

### The core primitive: intent

Everything in Vibe derives from one action: **a user commits to a place or an area
for a time window tonight.** That single signal produces:

- The heat on the map
- The forecast ("LES is going to peak at 11pm")
- The social payoff (your friends see you're going)
- The promo trigger (a code, once arrival is verified)
- The group thread (everyone going to the same place, in one chat)

If intent is expensive to give or gives nothing back, the product dies. This is
exactly how Foursquare's check-in died: the action cost something and returned only
a badge. **Intent must be one tap and must pay out immediately.**

---

## 3. Core flows

### 3.1 Cold open → location

First launch drops the user straight onto the map centered on their location.
No signup wall, no onboarding carousel, no tutorial. Google Maps opens on where you
are; so do we.

- Location permission is requested with a single in-context screen explaining the
  payoff ("see what's happening around you tonight").
- **The map is browsable before signup.** Account creation is only required to
  declare intent, post, or add friends. Never gate the value behind a form.
- Fallback if permission is denied: city picker, degraded but functional.

### 3.2 The map

The primary surface. A map of the city rendered as an energy field.

**What the heat means.** Not "how many people are inside" — that's Google's product
and it's already commoditized. Vibe's heat is a composite:

```
VibeScore(venue, t) =
      w₁ · declared intent for time window t
    + w₂ · verified arrivals (geofenced)
    + w₃ · story velocity (posts per minute, recency-weighted)
    + w₄ · forecast lift for t
    − w₅ · staleness penalty
```

Weights are tuned empirically per market; see
[Architecture §4](06-architecture.md#4-the-vibescore).

**Zoom levels carry different meanings:**

| Zoom | Shows | Why |
|---|---|---|
| City | Neighborhood blobs (LES, Williamsburg, West Village) | The "where's popping" question is answered at neighborhood level first |
| Neighborhood | Block-level density + top venues | Narrowing down |
| Street | Individual venue pins with live state | Committing |

**The time scrubber.** This is the feature that separates us from every busyness map
in the market. The map is not a snapshot — it's a **timeline**. A slider runs
8pm → 2am. Drag it forward and the map re-renders with forecast heat. At 6pm you can
see what 11pm is going to look like.

This is the Google Maps traffic analogy made real: *leave now vs. leave at 9 and
here's what you'll hit.*

**Friends layer.** A toggle overlays where your friends have committed. For most
users this becomes the default view within a week — it's the highest-signal layer
we have, and it's the one no competitor can copy without our social graph.

### 3.3 Venue view — the story-first tap

Tapping a venue pin does **not** open a details page. It **immediately opens the
story** — full-screen vertical video of what that venue looks like right now,
Instagram-story mechanics (tap to advance, swipe to exit, hold to pause), each clip
timestamped and geofence-verified.

The rationale: "what is the vibe" is a question that a 4-second video answers
completely and 300 words of review text answers not at all. Lead with the answer.

Swiping up from the story reveals the venue detail sheet:

- Live state: intent count, verified arrivals, current story volume
- **Line / wait / cover** (see §3.7 — the most-wanted and least-served data in nightlife)
- Tonight's forecast curve
- Promos (§3.6)
- Rating, price band, genre tags, hours
- Friends going
- Actions: **I'm going** · Share to group · Directions · Reserve/tickets

**The canonical venue rule.** Every story about a venue lands on *that venue's*
page. When a user posts, the location field searches **only our venue database** —
free-text location entry is not possible. This is a deliberate constraint and it is
one of our most important structural decisions.

Instagram let location tags fragment across thousands of near-duplicate entries and
then deprecated location story pages entirely. Snap Map has venue content but it is
non-canonical and buried. If every clip about a venue reliably accumulates in one
place, **Vibe becomes the only real-time video record of a city's nightlife** — an
asset that compounds nightly and that no competitor can retroactively rebuild.

### 3.4 Time-of-day modes

A venue is not one thing. The same room is brunch at 11am, happy hour at 6pm, and a
different planet at midnight. The venue page splits by daypart:

`Brunch · Day · Happy Hour · Dinner · Night · Late`

Each daypart carries its own stories, its own forecast curve, its own promos, and
its own rating. A place can be a 4.6 for happy hour and a 2.9 at midnight, and users
deserve to know that.

**This is also the monetization surface.** A venue buys visibility *within a
daypart* — see §3.6 and [Roadmap §Monetization](04-roadmap.md#monetization-sequence).

### 3.5 Friends: sync, add, invite

After the user has seen the map work — never before — we prompt to connect.

- Contact sync with clear, honest framing about what we upload and what we don't
  (hashed identifiers only, see [Architecture §7](06-architecture.md#7-privacy--safety-architecture))
- Invite via WhatsApp, SMS, iMessage, Instagram DM — each producing a **link that
  renders as a rich preview of a real place or plan**, not a generic "download my app"
- Friend requests are mutual-consent. There is no one-way following in v1 —
  asymmetric follows plus location intent is a safety problem we don't need.

**The invite artifact is the growth engine, not a growth feature.** Every share must
work for a recipient who does not have the app: the link opens a web page showing the
venue, the live vibe, and who's going. Install is an upsell on a page that already
delivered value. See [Marketing §3](05-marketing.md#3-the-share-loop).

### 3.6 Promos

Venues publish time-boxed offers: *"Here before 10pm — first beer free."*

**Redemption mechanic.** When a user claims a promo, we generate a **Vibe code** —
a short alphanumeric string delivered to *both* the user's app and the venue's
dashboard. The code must match at both ends to redeem. Single-use, expires with the
promo window, and only issues once **arrival is verified by geofence**.

This design does three things at once: it prevents code sharing, it gives the venue
hard proof that Vibe drove a specific customer through the door (the number that
justifies their spend), and it converts a soft "intent" into a confirmed arrival that
makes the map more honest.

Deliberately, redemption needs **no POS integration** in v1 — the venue opens a web
page and types the code. POS integration is a Phase 3 optimization, not a launch
dependency. Requiring Toast/Square integration before launch would gate us on
partnerships we can't yet command.

> **Legal constraint — this is not optional.** Seven states prohibit happy-hour
> style drink discounting or its advertisement: **Alaska, Massachusetts, North
> Carolina, Oklahoma, Rhode Island, Utah, Vermont.** Illinois repealed its ban in
> 2015 but caps specials at 4 hours/day and 15 hours/week. The promo engine must be
> **jurisdiction-aware from the first line of code** — offer types are gated by the
> venue's state, and alcohol-discount promo types simply do not render in banned
> states. Retrofitting this later means either pulling the feature in seven states or
> shipping a compliance incident. NYC is unaffected, so this does not block launch.

### 3.7 Line, wait, and cover — the underserved question

Ask anyone what they actually want to know before leaving the house and it isn't the
rating. It's: **is there a line, what's the cover, and will I get in?**

No one serves this well. It's crowd-sourced in one tap from users who have verified
arrival ("No line / 5 min / 20+ min" · "No cover / $X"), decays fast (30-minute
half-life), and is displayed with an explicit confidence and timestamp. This is
cheap to build, uniquely useful, and generates a reason to open the app *while
already out* — which is when we otherwise lose the session.

### 3.8 Group chat & plans

Positioned in the original concept as a long-term feature. **We think it's closer to
the core than that**, and the reasoning is in
[Strategy §2](03-strategy-and-risks.md#2-the-strategic-reframe).

The minimum version, which should ship early:

- **The Plan object.** A place + a time + a set of people. Created in one tap from a
  venue page. Shareable as a link. The plan is the unit of coordination, not the chat.
- **Auto-thread.** Everyone who commits to the same plan lands in one thread.
- **Embedded venues.** Sending a venue into a chat renders a live card — current
  vibe, who's going, one-tap join — not a dead URL.

Full standalone messaging (WhatsApp-style, arbitrary threads) is a Phase 3 concern.
Chat that exists only around plans is defensible; chat that competes with iMessage
is not.

---

## 4. What we are explicitly *not* building

Stated so we can defend the boundary later:

- **A review site.** Ratings exist as venue metadata; we're not competing with Yelp
  or Beli on depth of written review.
- **A ticketing platform.** We link out to Dice, Posh, Resy, Eventbrite. Owning
  ticketing means owning refunds, chargebacks, and fraud — a different company.
- **A dating app.** Location intent plus stranger discovery is a safety surface we
  are not equipped to run, and it changes who downloads the app in a way we can't
  reverse.
- **A general-purpose messenger.** See §3.8.

---

## 5. Success metrics

The vanity metric is downloads. The metrics that actually predict survival:

| Metric | Why it's the one that matters | Target (launch neighborhood) |
|---|---|---|
| **Intent density** | Active users declaring intent ÷ people actually out in the area. Below threshold the map looks dead and nothing else matters. | **3–5%** |
| Thursday–Saturday DAU/WAU | Nightlife is a 3-day-a-week product; measuring 7-day averages hides everything | > 0.55 |
| Intent → verified arrival | Is declared intent honest? Drives forecast quality and promo trust | > 40% |
| Plans with ≥ 3 people | Is the group loop working? Solo users churn; groups don't | > 30% of plans |
| Stories per active venue per night | Is the content engine self-sustaining? | ≥ 3 |
| Invite → install | The growth loop's only real number | > 20% |

**Intent density is the headline.** Everything else is diagnostic. See
[Strategy §3](03-strategy-and-risks.md#3-the-cold-start-problem-the-only-problem).
