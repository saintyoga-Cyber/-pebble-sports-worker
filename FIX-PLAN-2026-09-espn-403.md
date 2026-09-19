# Fix Plan: Sept 2026 — ESPN 403 (Akamai) breaks teams list and games

**Status:** Proposed — awaiting approval, NO code changes made
**Repo affected:** `-pebble-sports-worker` (watch app and pkjs are NOT involved)
**Symptom:** Settings page shows **"Could not load teams (HTTP 502)"** when picking
NHL teams, at the start of the 2026-27 hockey season.

---

## Root cause

Our worker has not changed since June 11 (`fd7032e`). ESPN's edge did.

`site.api.espn.com` sits behind **Akamai**. Akamai now rejects requests from
datacenter clients (Cloudflare Workers) that send **no User-Agent or a
browser-like User-Agent**, returning **403 AkamaiGHost**. Counterintuitively it
*allowlists honest non-browser UAs* (`curl/…`, `python-requests/…`,
`Go-http-client/…`), because a browser UA without a matching TLS fingerprint
looks like spoofing.

**None of our three ESPN fetch call sites send any headers at all:**

| Line | Call site | Headers |
|---|---|---|
| `src/espn.ts:288` | generic scoreboard (NHL/NBA/MLB/NFL) | none |
| `src/espn.ts:362` | FIFA-WC scoreboard | none |
| `src/espn.ts:450` | teams list (powers the settings picker) | none |

That is consistent with every observed symptom and with the timing (a server-side
change on ESPN's side, no deploy on ours).

### Why it surfaces as 502 on teams

`handleSportsTeams` (`src/routes.ts:94-101`) returns 502 whenever `getSportTeams`
**throws**. A 403 from Akamai throws at `if (!res.ok)` (`espn.ts:454`); an HTML
Akamai error page would also throw at `res.json()`. Note a *response-shape*
change could NOT produce this 502 — `rawTeams ?? []` would yield an empty list
with HTTP 200 — so the upstream really is failing, not merely changing.

### Blast radius — the silent half

This matters more than the 502:

`fetchScoreboardForSport` (`espn.ts:293-297`) **catches every error and returns
`[]`**. So the same Akamai 403 that loudly breaks the settings picker makes the
games endpoint **silently return `{"games":[]}`** — no pins pushed, empty watch
list, no error anywhere. This is the identical failure mode that hid the FIFA
`fifa.world` slug bug for weeks in June.

**Expected combined symptoms:** settings picker 502 (loud) + no pins and an empty
on-watch list (silent), all from one cause.

---

## Fix 1 — Route every ESPN call through `espnFetch` (CRITICAL, ship alone)

**File:** `src/espn.ts`

Add one helper and use it at all three call sites:

```ts
const ESPN_UA = "curl/8.7.1";  // honest non-browser UA — Akamai allowlists these

async function espnFetch(url: string, init: RequestInit = {}): Promise<Response> {
  // retry 403/429/5xx with short backoff; keep the existing AbortController
  // timeout behaviour for the teams call.
  const headers = { "User-Agent": ESPN_UA, "Accept": "application/json", ...init.headers };
  // … up to 3 attempts, ~250ms/750ms backoff …
}
```

- Do **not** send a browser-like User-Agent — that is what Akamai blocks.
- Keeps the existing 10s timeout on the teams path and the 60s scoreboard cache.
- Criticality: touches the single data path every feature depends on → ships as
  its own change, nothing bundled.

---

## Fix 2 — Stop failing silently / stop failing hard (ship separately, after Fix 1)

1. **Serve stale teams instead of 502.** `getSportTeams` (`espn.ts:472+`) only
   returns cache inside the 24h TTL; on a refresh failure it throws even when a
   slightly-stale list exists. Return the stale list instead. Worth backing this
   cache with the existing **KV namespace**, because Worker isolates are
   ephemeral and the in-memory cache is usually cold.
2. **Surface the upstream status.** Include the real ESPN status in the 502 body
   (`{"error": "...", "upstream": 403}`) so the next incident is diagnosable from
   the phone, without the Cloudflare dashboard.
3. **Stop the scoreboard swallowing errors.** Distinguish "no games today" from
   "ESPN failed" so an upstream outage can never again look like an empty
   schedule. (Pairs with the existing on-watch debug pin.)

---

## Verification

Before the fix, confirm the upstream status (either is enough):

1. **Cloudflare dashboard** → Workers → `pebble-sports-worker` → Logs. Look for
   `[/api/sports/teams] failed to load nhl: Error: ESPN nhl teams HTTP <status>`.
   `403` confirms this plan. `404` would instead mean a changed URL/slug (the
   June FIFA failure mode). `5xx` means an ESPN outage → Fix 2 alone.
2. **Debug pin on the watch** (diagnostics are still enabled from June): if it
   reads `0 games in snapshot` while a followed team is playing, the silent half
   is confirmed.

After deploying Fix 1:

- `GET /api/sports/teams?sport=nhl` returns the 32-team list (was 502).
- `GET /api/sports/games?sport=nhl&teams=<ids>` returns real games (was `[]`).
- Settings picker lists teams; save; open the watchapp → pins and list populate.
- Cron logs show `[timeline] PUT sports-… → 200`.

## Not verified from the dev sandbox

The sandbox proxy denies both `workers.dev` and `site.api.espn.com`
(403 CONNECT policy denial), so the live endpoints could not be probed from here.
The root cause above is derived from the code paths plus documented reports of
the same Cloudflare-Worker → ESPN/Akamai 403 and its `curl` User-Agent fix.
Step 1 of Verification is what turns this from "very likely" into "confirmed".
