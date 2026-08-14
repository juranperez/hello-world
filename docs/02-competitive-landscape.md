# Competitive Landscape

> **Headline finding:** the live nightlife heat map is not a novel idea. At least
> eight apps are shipping some version of it right now. One of them describes its map
> in exactly the words we used — "packed, chill, or dead."
>
> This is not a reason to stop. It's a reason to be precise about what the actual
> defensible asset is, because **it is not the heat map.**

---

## 1. Direct competitors — apps doing our exact thing

These are live, in market, today.

| App | What it does | Where it's weak |
|---|---|---|
| **Current** | Live heat map showing venues "packed, chill, or dead." DC-focused. | Single city. Busyness-only — no forward intent, no forecast, no group loop. |
| **Clubly** (Toronto, f. 2021, team of ~5) | Check-ins, RSVPs, "Moments," friend feed, cover payment, queue-skip. Venue-side tooling. | Closest to our full concept. Venue-ops-led rather than consumer-led — it's a marketplace with a social skin. Geographically stuck. |
| **Crowds** | Interactive heat map, Philadelphia venues. | Single city, thin social layer. |
| **Wave** | "See where to go, who's out, what's happening" in real time. | Marketing-forward, unclear density. |
| **SocialSpark** | "Live social map… see where the energy is right now, check in." | Same concept, same cold-start wall. |
| **HotSpot** | Real-time crowd data highlighting "where the action is right now." | Crowd data without a social graph is just a worse Google. |
| **AfterSync** | Nightlife + social. | Minimal traction signal. |
| **BarGlance** | "Know before you go." | Long-lived, never broke out — instructive. |

**The pattern is unmistakable, and it's the single most useful thing in this
document:** every one of these is a single-city app that has not broken out. They
have shipped essentially the feature set we described. None of them won.

They did not lose on features. **They lost on density.** A heat map with 200 users in
a city of 8 million renders an empty map, and an empty map is worse than no app —
it actively teaches the user the product is broken, and they don't come back for a
second look.

The lesson we should take: **feature parity with these apps is worth roughly
nothing. The entire contest is density strategy and retention mechanics.**

---

## 2. Adjacent giants — the ones who could actually hurt us

### Google Maps — Popular Times
The reference point for "busy." Enormous passive panel from Location History.

**What it can't do:** it is fundamentally *lagging* — it reports who is already
inside, delayed. It has no concept of intent, no social graph, no video, no
group coordination, and — critically — **no sense of whether busy is good.** A
packed airport McDonald's and a packed club render identically. Google has no
opinion about vibe and institutionally never will; "busy" is an infrastructure
metric to them, not a cultural one.

**Threat level: structural, not competitive.** They're unlikely to build nightlife
social. But note: Popular Times is *not* available through the official Places API,
so we cannot license it — a constraint on our own cold-start plan (see
[Strategy §3](03-strategy-and-risks.md#3-the-cold-start-problem-the-only-problem)).

### Snapchat — Snap Map
The most dangerous incumbent. Already has: a heat map of activity, location-tagged
video stories, the friend graph, and enormous penetration in exactly our demographic.

**What it can't do:** Snap Map content is *non-canonical* — clips attach to
geography, not to a venue entity, so nothing accumulates into a durable venue record.
There's no intent, no forecast, no promo rail, no venue relationship, and no way to
answer "where should we go" — only "where is stuff happening." Snap monetizes
attention, not local commerce, and has repeatedly declined to build merchant tooling.

Also relevant: **Snap acquired Zenly — the beloved friend-location app with tens of
millions of users — and shut it down in 2023.** They had the best social-location
product in the world and killed it. That's both a warning about the category's
difficulty *and* clear evidence of an unfilled hole in the market.

**Threat level: high but latent.** Our answer is venue-canonical content and the
merchant side — the two things Snap has structurally chosen not to do.

### Instagram
Where nightlife content actually lives. Venue tagging, stories, Close Friends.

**What it can't do:** Instagram **deprecated location story pages**. There is no
longer a reliable way to see "what's happening at this bar right now" on Instagram.
The content exists but is scattered across accounts and unfindable in real time.
There's no map, no intent, no forecast.

**This is the single largest open gap in the market, and it's the one we should
attack.** Instagram trained a generation to post from venues and then removed the
ability to *watch* a venue. That behavior is homeless. We can house it.

---

## 3. Proof the market is real (and funded)

- **Partiful** — 2M new users in 2025; ~500K MAU in Q1 2025, up **400% YoY**;
  **$27.3M raised, a16z-backed**; core demo 20–30. Proves Gen Z will adopt a
  purpose-built going-out coordination tool over iMessage.
  **What it doesn't do:** Partiful is for *planned* events with a host and a guest
  list. It has nothing for spontaneous, "it's 8pm on a Thursday and we haven't
  decided." That's our entire use case.
- **Beli** — 75M+ reviews across 30,000 cities. Proves social + going-out ranking
  works at scale. **Retrospective by design** — it's about where you've been.
- **Posh** — nightlife/club-night ticketing, guest lists, SMS blasts. Owns the
  *promoted event*, not the *organic night out*. A natural partner, not a rival.
- **Dice / Resy / Dorsia / OpenTable** — own the transaction and the venue
  relationship. All are downstream of the decision we're trying to own. Good
  affiliate partners; dangerous if any decides to move upstream into discovery.

## 4. The graveyard — and what killed them

| App | Fate | The lesson |
|---|---|---|
| **Foursquare / Swarm** | Check-in died | The action cost effort and returned a badge. **Payoff must be immediate and social.** Also: splitting one app into two destroyed the user base — don't fragment. |
| **Zenly** | Acquired by Snap, killed 2023 | Beloved, tens of millions of users, still shut down. Location-social is expensive to run and a permanent safety liability. Left a real hole. |
| **IRL** | Shut down 2023 | Claimed 20M users, ~95% were fake. **Fabricated density is fatal** — and a permanent warning about how tempting bot-seeding becomes when the map looks empty. |
| **Down to Lunch / Houseparty** | Dead | Intent-broadcast apps spike and collapse without a durable reason to return. Novelty is not retention. |

---

## 5. Where the actual advantage is

The heat map is table stakes. Here is what we can own that others structurally
cannot:

### 5.1 Forward intent (nobody has this)
Every competitor measures **presence** — who's there now. We measure **intent** —
who's going, at what time. This is the difference between a traffic camera and a
traffic forecast, and it's the thing our original concept got right.

Forward intent is the only signal that lets you answer the question at 6pm, which is
*when the question is actually asked.* By the time a busyness map is useful, the
decision has already been made.

It's also the only signal a competitor cannot buy, scrape, or license. It only comes
from a social graph that chose to tell you.

### 5.2 The canonical venue story archive
Forcing every post through our venue database means Vibe accumulates the only
structured, searchable, real-time video record of a city's nightlife. Instagram
abandoned this. Snap's version is non-canonical. It compounds nightly and cannot be
rebuilt retroactively by a competitor — they'd need our back catalog *and* our
posting volume.

### 5.3 The group decision loop
Every competitor builds a map and stops. The map is not the job. **The job is getting
five people to agree in under ten minutes.** Nobody has built that, and it's the
part of the night that's actually painful.

### 5.4 The merchant relationship
Google won't sell to a 40-seat bar. Snap won't either. Instagram's ad tools are
built for e-commerce, not for a Tuesday-night promo. There is a real, unserved SMB
market here — and, importantly, the venue dashboard ("47 people have committed to
you tonight") is a **product no one else can offer**, because no one else has intent
data. See [Roadmap: Monetization](04-roadmap.md#monetization-sequence).

### 5.5 Line, wait, and cover
Universally wanted, universally unserved, cheap to build. See
[Product Spec §3.7](01-product-spec.md#37-line-wait-and-cover--the-underserved-question).

---

## 6. Positioning statement

> For people deciding where to go tonight, **Vibe** is the live map of where the
> night is heading — powered by what people are actually committing to, not reviews
> from last year.
>
> Unlike busyness maps that tell you where people *already are*, Vibe tells you where
> everyone *will be* — and gets your group to commit.

**We are not "the nightlife heat map app." Eight companies already are, and none of
them won.** We are the app that gets your group out the door.
