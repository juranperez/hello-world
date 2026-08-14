# Architecture

A build plan chosen for speed to a dense single neighborhood, not for hypothetical
scale. Everything here is deliberately boring where boring is cheaper.

---

## 1. Stack

| Layer | Choice | Why |
|---|---|---|
| Mobile | **React Native + Expo** | One codebase; nightlife needs iOS and Android simultaneously (bifurcating a friend graph by platform is fatal). OTA updates matter when you're iterating weekly. |
| Backend | **Supabase** (Postgres + PostGIS, Auth, Realtime, Storage, Edge Functions) | Postgres with PostGIS covers the entire geo workload. Row-level security enforces the privacy model *in the database*, which is where it belongs. Realtime gives live map updates free. |
| Web / venue dashboard | **Next.js on Vercel** | Share pages must be fast and SEO-visible — they're the top of the growth loop. |
| Maps | **Mapbox** | Better styling control than Google, materially cheaper at our volume, and vector styling is how the map gets a visual identity. |
| Video | Cloudflare Stream or Mux | Short vertical clips, aggressive TTL. |
| Push | Expo Notifications → APNs/FCM | |
| Analytics | PostHog | Self-hostable; funnels and session replay in one. |

Supabase and Vercel are both already wired into this workspace, which shortens setup
meaningfully.

---

## 2. Core data model

```sql
-- Canonical venues. Seeded from Foursquare OS Places (Apache 2.0), hand-enriched.
venues (
  id, fsq_id, name, slug,
  location geography(POINT, 4326),   -- PostGIS
  polygon  geography(POLYGON, 4326), -- geofence for arrival/story verification
  address, neighborhood_id, city_id, state_code,  -- state_code gates promo legality
  genre_tags text[], price_band, capacity_estimate,
  accessibility jsonb, hours jsonb,
  claimed_by, subscription_tier
)

-- Venues are not one thing. Brunch ≠ midnight.
venue_dayparts (venue_id, daypart, start_time, end_time, days_of_week[])

-- THE core primitive.
intents (
  id, user_id, venue_id NULL, neighborhood_id,  -- venue OR area-level
  time_window tstzrange,
  visibility enum('friends','neighborhood_aggregate'),
  created_at, expires_at,                       -- always ≤ 24h
  arrival_verified_at NULL                      -- geofence confirmation
)

stories (
  id, user_id, venue_id NOT NULL,   -- canonical: no free-text locations, ever
  media_url, duration_ms, daypart,
  posted_from geography(POINT),     -- must fall inside venues.polygon
  verified boolean, expires_at,     -- 24h
  moderation_state enum('pending','approved','removed')
)

plans (id, creator_id, venue_id, planned_for, thread_id, share_token)
plan_participants (plan_id, user_id, state enum('invited','in','out','arrived'))

friendships (user_a, user_b, state)   -- mutual consent only, no one-way follow

promos (
  id, venue_id, daypart, offer_text, terms,
  valid_window tstzrange, max_redemptions,
  allowed_in_state boolean            -- computed from venues.state_code
)
promo_codes (id, promo_id, user_id, code, issued_at, redeemed_at, redeemed_by_venue)

venue_reports (venue_id, user_id, line_minutes, cover_cents, reported_at)  -- 30-min half-life
```

**Why `venue_id NOT NULL` on stories is a load-bearing constraint:** it enforces the
canonical-venue rule at the schema level. Instagram allowed location fragmentation
and the resulting mess is why venue story pages are gone. A database constraint is a
cheaper guarantee than a code review policy.

---

## 3. Spatial indexing — H3

Use **Uber's H3** hexagonal grid for aggregation. Hexagons have uniform adjacency
(squares don't), which makes heat rendering and neighbor smoothing correct without
special-casing.

| Resolution | Edge | Use |
|---|---|---|
| r7 | ~1.2 km | City view — neighborhood blobs |
| r9 | ~174 m | Neighborhood view — block density |
| r10 | ~66 m | Venue clusters |

Precompute cell aggregates on a short interval rather than querying raw intents per
map pan. Store as a materialized rollup keyed by `(h3_cell, time_bucket)`.

**k-anonymity is enforced here, at the aggregation layer:** a cell with fewer than
**k = 5** contributors is not rendered. This is a privacy guarantee and simultaneously
prevents a sparse map from exposing individuals.

---

## 4. The VibeScore

```
VibeScore(venue, t) =
    w₁ · Σ intent(venue, t) · trust(user) · recency_decay(t)
  + w₂ · verified_arrivals(venue, t)
  + w₃ · story_velocity(venue, t)
  + w₄ · forecast_lift(venue, t)
  − w₅ · staleness(venue)
```

Rules that keep it honest:

- `trust(user)` weights by account age, verified-arrival history, and report accuracy.
  New accounts contribute near-zero — this is the primary anti-gaming defense.
- **Recency decay is aggressive.** Nightlife state at 9pm tells you little at
  midnight. Exponential decay, ~45-minute half-life.
- **Sponsorship is never an input.** Paid placement affects presentation only
  (badge, sort, highlight) and is always labeled. This is an architectural boundary
  precisely so it can't be quietly relaxed under revenue pressure.
- Weights are per-market config, tuned empirically. Don't hardcode.

Displayed as an energy band (`dead / chill / buzzing / packed / line out the door`)
plus genre — **not** a raw number. Users don't want a score; they want to know what
kind of night it is.

---

## 5. Forecasting

**Start embarrassingly simple.** No ML in Phase 3.

```
baseline(venue, dow, hour) = median(VibeScore over trailing 8 weeks, same dow+hour)
forecast(venue, t)         = baseline(venue, dow(t), hour(t)) × today_lift × weather_adj
today_lift                 = observed_so_far(today) / baseline_so_far(today)
```

That's a seasonal baseline with a same-day correction — the same shape as
traffic-prediction heuristics, implementable in SQL, and it will be right often
enough to feel magical. Layer in:

- **Weather** (free, and genuinely predictive of going-out behavior)
- **Event calendars** — a show at a nearby venue moves the whole block
- **Holidays, paydays, game nights**

Move to a learned model only when we have enough history that the baseline is
provably the bottleneck. Most likely: gradient-boosted trees on tabular features, not
anything exotic.

**Cold-start venues** inherit the neighborhood + genre + capacity-band average.

---

## 6. Real-time delivery

- Supabase Realtime channels scoped **per H3 cell** — clients subscribe only to
  visible cells, so a map pan changes subscriptions rather than re-polling.
- Aggregates push on a 30–60s interval. Nightlife does not need sub-second updates,
  and pretending otherwise burns battery on the exact device we need alive at 1am.
- Battery discipline is a product feature: no background location polling, ever. We
  don't track continuous position (see §7), which conveniently makes this easy.

---

## 7. Privacy & safety architecture

The privacy model is enforced in the database, not in the client.

- **Postgres row-level security** governs who can read venue-level intent. A client
  bug cannot leak precise intent because the query returns nothing.
- **Two-tier precision** is a schema property: `visibility` on `intents` decides
  whether a row is readable venue-precise (mutual friends) or only as a neighborhood
  aggregate (everyone).
- **No continuous location is ever stored.** We store declared intent for a window
  plus discrete geofence-verified arrival events. There is no movement history in the
  database to leak, subpoena, or breach. This is the strongest safety decision
  available to us and it should be a public, explicit product claim.
- **TTL everywhere.** Intents and stories expire in 24h; a nightly job hard-deletes.
- **Contact sync** uploads salted hashes only. Non-user contacts are never persisted.
- **Blocks** are applied at query time, including exclusion from aggregate cells the
  blocker contributes to.

---

## 8. Moderation pipeline

```
upload → automated screen (nudity / violence / CSAM hash-match)
       → geofence verify (inside venues.polygon, within time window)
       → publish (optimistic) ─┬─→ user reports ──→ human review queue
                               └─→ venue dispute ──→ human review queue
```

Human review must be staffed to **nightlife hours (Thu–Sat, 9pm–3am)**, which is when
both volume and severity peak. Most plans staff moderation to business hours and
discover the mismatch during their first incident.

---

## 9. Third-party data

| Source | Use | Terms |
|---|---|---|
| **Foursquare OS Places** | Canonical venue seed, 100M+ POIs, 22 attributes, monthly refresh | **Apache 2.0 — free commercial use.** Parquet on S3 / Iceberg; query with DuckDB. |
| **Overture Maps Places** | Cross-check and gap-fill (~64M POIs) | Open |
| Mapbox | Tiles, geocoding | Commercial |
| Weather API | Forecast input | Commercial, cheap |
| Dice / Posh / Eventbrite | Event feeds for seeded heat | Public APIs / partnership |

> **Google Popular Times is not available via the official Places API and must not be
> scraped.** It cannot be part of the cold-start plan — the legal and reliability
> risk is not worth it, and Foursquare OS Places covers the venue-data need for free.

---

## 10. Build order

Follows the [roadmap](04-roadmap.md) gates:

1. Venue ingest + enrichment pipeline (Phase 0)
2. Auth, friend graph, RLS privacy model — **before** any location feature
3. Intent write path + H3 aggregation + map render
4. Story capture, geofence verification, moderation
5. Plans, threads, share pages
6. Forecast baseline + time scrubber
7. Venue dashboard, promo engine, billing

**The privacy model is step 2 for a reason.** Retrofitting row-level security onto a
shipped location product is close to a rewrite, and every day it's deferred is a day
of data written under the wrong assumptions.
