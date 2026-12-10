# CompostIQ — Execution Plan v2 (locked decisions + win path)

## Locked decisions (from you)
1. **Hardware: simulator-first** — pixel-perfect ESP32 simulator streaming the exact
   firmware payload format. Deck + UI label it honestly: *"Simulated sensor feed —
   firmware ready, hardware kit planned"*. (Buy the ₹1–1.5k kit later if possible;
   the ingest API stays identical either way.)
2. **Fresh project** — no SSIP/GVP-Guard story anywhere (deck, repo, demo). New name
   already matches the PS: **CompostIQ**. Code gets forked quietly and rewritten;
   branding is 100% new.
3. **Winning bar: everything better than normal** — UI/UX 5–7×, impressive frontend,
   this is the stated priority because it directly raises the selection rate.

---

## 1. Product definition (what we build)

**CompostIQ** — AI-powered, IoT-enabled smart dustbin + decentralized organic
waste-to-compost platform for housing societies. One bin → sensors → batch lifecycle
→ explainable AI → operator actions → harvest → inventory → circular marketplace →
impact numbers.

**Demo narrative (one continuous story, every essential row touched):**
intake (weigh + segregate) → batch created (unique ID) → live sensor stream
(temp/moisture/weight) → anomaly fires (too dry) → AI recommends *"spray 200 ml → stir
→ recheck"* → operator executes → **moisture recheck improves (the hero loop)** →
maturity estimate reaches Ready → inspection + operator approval → harvest weight →
inventory → marketplace listing → buyer order → impact dashboard.

---

## 2. UI/UX — the 5–7× bar (concrete, not vibes)

This is the differentiator. Every screen must hit ALL of these:

| Dimension | Normal teams do | We do (5–7×) |
|---|---|---|
| Theme | generic light Bootstrap | **eco-premium dark**: bg `#0A0E0C`, surface `#121814`, elevated `#17201B`, border `#26312B` |
| Brand | default green | brand green `#35D07F`, ripe-amber `#F2A93B`, compost-earth `#C98A4B`, danger `#FF6B5E`, text `#EAF3EE`, muted `#93A69C` |
| Type | system font | **Montserrat** (matches the QUASAR deck), strict scale: 24/16/14/12, eyebrow labels UPPERCASE with 4px green bar |
| Data | lorem rows | **real Indian data**: society names (Sunrise Residency, Green Valley CHS), ₹ prices (₹40/5kg bag), kg/°C/%, Pune/Ahmedabad |
| Motion | none | live pulse dots, **ticking numbers**, animated sparklines, stage-progress fills, toast slide-ins |
| States | blank | skeleton loaders, empty states, hover/focus, offline chip, error toasts — every screen |
| Honesty | fake "AI" | estimate chips (`estimate · not measured`), `simulated feed` badge, predicted≠actual everywhere |
| Density | marketing whitespace | real B2B operational density — full canvas, no hero sections |

**Signature moves (appear repeatedly, become "their look"):**
1. **Live telemetry ticker** — a persistent strip showing raw JSON frames ticking
   (`{"temp_c": 54.2, "moisture_pct": 58.1, ...}`) — proves "real data format".
2. **Stage stepper** — Active → Curing → Ready for Harvest with animated fill + timestamps.
3. **Recheck badge** — after any correction: `before 38% → after 57% ✓` delta chip.
4. **Evidence chain** — every event row shows a truncated SHA-256 + "verified" check.
5. **Honesty chips** — amber outline chips on anything estimated.

---

## 3. Simulator spec (ESP32 emulation — pixel-perfect)

**Transport:** HTTP `POST /api/v1/telemetry` (and optional MQTT topic
`societies/{sid}/bins/{binId}/telemetry`) — the firmware will use the same contract.

**Payload (the exact frame the simulator ticks out):**
```json
{
  "device_id": "CIQ-BIN-001",
  "fw": "1.0.0",
  "ts": "2027-01-23T10:41:07+05:30",
  "temp_c": 54.2,
  "moisture_pct": 58.1,
  "weight_g": 12480,
  "tray_state": "closed",
  "rssi_dbm": -61
}
```

**Realistic compost physics (time-compressed, 1 demo day ≈ 21 process days):**
- Temp: ambient 30 °C → mesophilic rise → thermophilic 55–65 °C peak (days 2–6) →
  decline to ambient as it cures. Stirring causes a visible −3–5 °C dip.
- Moisture: starts ~62%, drifts down ~1%/day; spray +18–22%; dry-material add −6–8%;
  target band 50–65% (green), <40 dry alert, >72 wet alert.
- Weight: −0.8%/day (moisture loss + CO₂); harvest ≈ 62–68% of intake weight.
- Anomalies injectable: sensor disconnect (stale frames), spike >70 °C (self-heating),
  moisture out-of-band, weight jump (foreign object).
- **Simulator console screen**: device panel with start/stop, speed (×1/×10/×60),
  anomaly injection buttons, and the live raw-frame log — this becomes a demo set piece.

---

## 4. What we reuse vs build (repo, quietly)

**Reuse (rewrite in place, no provenance story):** FastAPI skeleton, `/api/v1` +
SQLite, JWT + write-guard (extend to 4 roles: Society Admin / Operator / Buyer /
Platform Admin), append-only event log → **batch chain-of-custody**, approve/reject
audit rows → **inspection & operator approval**, SSE live channel → **sensor stream +
alerts**, Docker + CI + tests + metrics, offline static fallback.

**Build (the domain — ~2–3 weeks):**
1. Sensor ingest + simulator (frames above) + device-connectivity/staleness detection
2. Batch model + lifecycle state machine (Active → Curing → Ready, timestamped transitions)
3. Stirring scheduler + due-alerts + safety-interlock flags
4. **Moisture correction loop** (recommend quantity → operator executes → recheck delta) ← hero
5. Explainable maturity estimation (features + reasons, `estimate` label) + anomaly
   detection + predicted-output vs actual-weight
6. Segregation intake flow (wet/dry, contaminants excluded, logged)
7. Inventory + marketplace (listings, buyer match + indicative price, orders,
   internal reuse)
8. Impact reporting (waste processed / compost produced / reused-sold — estimates flagged)
9. Full CompostIQ UI (design system above)

---

## 5. PPT plan (due 25 Dec) — same pipeline as SANKET

- Official template, team slide + exactly 5 content slides, no instruction slides.
- Slide map: **01 Problem & solution** (society waste pain → CompostIQ one-liner) ·
  **02 Technical approach** (IoT pipeline flowchart: bin → ESP32 → ingest → AI →
  actions → dashboard → marketplace) · **03 Feasibility** (simulator-first honesty +
  hardware kit plan + safety interlocks) · **04 Impact** (recheck-loop hero screenshot +
  stage chevrons + outcomes) · **05 Business & market** (marketplace + society pricing +
  2×2 matrix vs composting players).
- **Visuals:** CompostIQ screenshots (Stitch-generated + our HTML mockups via the
  make_shots toolchain), flowchart, chevrons, matrix — everything the SANKET deck has.
- **Audit:** keyword-check against the **15 waste essential rows** (like the 21/21
  fintech audit) + structure checks + 0 overflow + fonts +2pt rule stays.
- Template rule 6 (no AI-generated content) still applies — team reviews every line.

## 6. UI screen pack (Stitch) — `stitch_prompts_compostiq.md`
7 screens: Live Operations Dashboard · Batch Traceability · Correction Loop (hero) ·
Marketplace · Operator Mobile (intake/stir) · Impact & Access · Simulator Console.

## 7. Timeline
| When | What |
|---|---|
| Now | Stitch screens (generate tonight) · mockups for PPT |
| → 18 Dec | **PPT rebuild for CompostIQ** + 15-row audit (deadline 25 Dec) |
| 18–23 Dec | Backend core: ingest, batches, lifecycle, event log |
| 23–31 Dec | Correction loop + maturity AI + marketplace + full UI |
| → 15 Jan | Integration, anomaly library, demo rehearsal |
| 23–24 Jan | Hackathon: lock simulator, run the 90-second story |

## 8. Risks & counters
- **Prior-work policy** → fresh branding, no story, substantially new code (we're
  rebuilding the entire domain anyway).
- **"No real sensors" hit** → honest `simulated feed` chip + identical firmware
  contract + kit shopping list in the deck; judges reward honesty (SANKET lesson).
- **100-team field** → recheck-loop demo + chain-of-custody + built marketplace:
  three things most teams won't have.
- **Demo failure** → offline static mode + pre-seeded 21-day batch + x60 speed run.
