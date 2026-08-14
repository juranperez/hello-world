# Roadmap

Phases are gated by **density**, not by calendar. Shipping Phase 3 into a city that
never cleared Phase 1's density gate is how the other eight apps died.

---

## Phase 0 — Foundations (pre-launch)

Goal: the map is credible with zero users.

- Ingest **Foursquare OS Places** → canonical venue database, NYC subset
  (Apache 2.0, free commercial use). Cross-check against Overture Places.
- Manually enrich the launch neighborhood: hours, dayparts, genre tags, photos,
  accessibility, price band. ~200–400 venues, done by hand. This is unglamorous and
  it is the single highest-leverage work in Phase 0.
- Venue claim + self-serve onboarding flow
- Trademark clearance on "Vibe" ⚠️ *do this first — it gates all brand spend*
- Legal review: promo compliance, dram shop, contact sync, moderation policy
- Design system, brand, App Store assets

**Gate:** every venue in the launch neighborhood has real data and a daypart
structure. No blank pages.

---

## Phase 1 — The Vibe Map (MVP)

Goal: prove people will declare intent, in one neighborhood.

**Ship:**
- Map-first cold open, location permission, browse-without-signup
- Neighborhood → venue zoom with heat rendering
- **Declare intent** — one tap, time-windowed, expires nightly
- Venue page: story-first tap, daypart split, live state
- **Story posting**, geofence-verified, canonical venue search only
- Contact sync, mutual friend requests, invite via WhatsApp/SMS/iMessage
- Friends layer on the map
- Ghost mode + full privacy defaults (non-negotiable, ships in v1)
- Seeded supply layers 0 and 1

**Deliberately deferred:** forecasting, promos, group chat, venue dashboard.

**Gate → Phase 2:**
`intent density ≥ 3%` in the launch neighborhood on Thu/Fri/Sat
**and** `Thu–Sat DAU/WAU > 0.5`.
If we don't clear this, we fix retention. **We do not add cities.**

---

## Phase 2 — The Group Loop

Goal: turn a solo browsing toy into something a friend group depends on.

- **The Plan object** — place + time + people, created in one tap
- Auto-threads for everyone on the same plan
- Embedded live venue cards in chat
- Share artifacts that render for non-users (web preview, no install required)
- **Line / wait / cover** crowd-sourced reporting
- Verified arrival (geofence) + flake-rate tracking
- Morning-after recap

**Gate → Phase 3:** `>30% of plans have ≥3 participants`, `invite→install >20%`.

---

## Phase 3 — Forecast & Money

Goal: the "leave now or leave at 9" product, and first revenue.

- **Time scrubber** — 8pm→2am forecast slider
- Forecast model (see [Architecture §5](06-architecture.md#5-forecasting))
- **Venue dashboard** — live intent, projected peak, arrival attribution
- **Promo engine** with dual-sided Vibe codes, jurisdiction-gated
- Daypart-scoped sponsored placement, clearly labeled
- Venue self-serve billing

**Gate → Phase 4:** ≥40 paying venues in one neighborhood, promo redemption >15%.

---

## Phase 4 — Expansion

Only now. Neighborhood by neighborhood, each with its own density gate — never
"launch a city."

- LES → East Village → Williamsburg → Lower Manhattan → …
- Playbook: seed venues → local marketing push → density gate → next
- Second city only after NYC has 3+ dense neighborhoods

---

## Phase 5 — Long term

- Full messaging
- Ticketing/reservation partnerships (Dice, Posh, Resy) with affiliate revenue
- Post-night / 2am mode
- Solo & new-in-town mode
- Vibe+ consumer subscription (advanced forecasts, perks)
- Aggregate market insights for venue groups and brands

---

## Monetization sequence

Order matters more than the list. **Sell the dashboard before the ad.**

| Order | Product | Why this order |
|---|---|---|
| 1 | **Venue subscription — the intent dashboard** | *"47 people have committed to you tonight; projected peak 11:15pm."* No competitor can offer this — it requires intent data. It's a real operations tool (staffing, inventory), it's a subscription, and it's the easiest first sale. |
| 2 | **Promo redemption fees** | Dual-sided Vibe codes give hard attribution — the venue sees exactly which customers we drove. Charge per redemption; the ROI proves itself. |
| 3 | **Sponsored daypart placement** | Only once the map has trust to spend. Always labeled, **never alters the VibeScore**. |
| 4 | **Affiliate** — tickets/reservations | Downstream of a decision we already own. |
| 5 | **Consumer premium (Vibe+)** | Last. Consumer subs need love the product hasn't earned yet. |

> **On the paid-highlight feature from the original concept:** it's real revenue and
> it should exist — but placing it first is a mistake. A truth-map that visibly sells
> its truth loses the users the ads are sold against, and venue ad budgets are small
> and hard to sell at low density anyway. **The dashboard is the better first
> product**: higher willingness to pay, recurring, and it makes venues dependent on us
> rather than merely advertising with us. Highlighting then sells itself to venues
> already logging in nightly.

---

## Team shape (first hires)

Ordered by when the constraint actually binds:

1. **Mobile engineer** (React Native/Expo)
2. **Backend/geo engineer** (Postgres/PostGIS, real-time)
3. **Community/nightlife lead** — *the most underrated hire.* Density is won by
   someone with real relationships on the ground, not by ads. In nightlife, supply is
   a relationship business.
4. Content/marketing lead (owns "What's the Vibe?")
5. Trust & safety / moderation ops — before scale, not after an incident
