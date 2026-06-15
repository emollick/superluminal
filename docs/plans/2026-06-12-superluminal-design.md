# SUPERLUMINAL — design

A field guide to faster-than-light travel. Single-file three.js piece: you sit in the
viewport of a test ship on one canonical route — **Sol → Proxima Centauri, 4.2465 ly** —
and engage twelve different FTL drives, each with bespoke visuals, honest instrumentation,
and a museum placard. Fiction and theory side by side, judged by the same clocks.

## Why this shape

- The user demos things (talks, classes). One fixed route makes every drive comparable;
  the differences (instant vs. 21 h vs. 4.25 yr; what the sky does; what it costs) carry
  the content. A race/animation mode was considered and cut: per-drive transits plus a
  log-scale comparison chart communicate better than racing icons across nine orders of
  magnitude.
- Single HTML file in its own folder — house pattern (STRATA, FLIPSIDE, Library of Babel).
- three.js 0.164.1 via jsdelivr importmap (pattern proven in STRATA). Google Fonts CDN.
  Runs from file:// or any static server. Desktop-first.

## Exhibit roster

| #  | Name | Source | Speed model |
|----|------|--------|-------------|
| 00 | Photon (control run) | physics, baseline | exactly c — 4.25 yr |
| 01 | Warp Drive | Star Trek (1966) | TNG scale v=w^(10/3)c, throttle warp 1–9.99 |
| 02 | Hyperdrive | Star Wars (1977) | ~10⁷c class; streak → blue tunnel |
| 03 | Jump Drive | Battlestar Galactica (2004) | instant; spool-up + red-line range |
| 04 | Foldspace | Dune (1965) | instant; space folds, Navigator hazard scan |
| 05 | Infinite Improbability Drive | Hitchhiker's (1979) | "almost simultaneously everywhere" |
| 06 | The Immaterium | Warhammer 40,000 (1987) | unreliable: realtime drawn from a distribution, rare early arrival |
| 07 | Stargate | Stargate (1994) | instant; gate network constraint, 38-min window |
| 08 | Alcubierre Metric | Alcubierre (1994) | arbitrary; spacetime-grid bubble, energy-budget timeline '94→'97→'99→'11 |
| 09 | Traversable Wormhole | Morris & Thorne (1988) / Interstellar (2014) | instant; lensed throat, Einstein ring |
| 10 | Krasnikov Tube | Krasnikov (1995) | two legs: lay tube at 0.999c, return inside it; spacetime inset |
| 11 | Tachyon Channel | Feinberg (1967) | not a ship — interactive antitelephone causality diagram |

Placard fields per exhibit: SOURCE / MECHANISM / WHAT PHYSICS SAYS / NUMBERS /
CAUSALITY / SIM NOTES, plus cross-links (Trek↔Alcubierre, Interstellar↔Morris-Thorne,
Stargate↔wormhole networks). A background research agent is verifying all canon numbers
and physics figures; copy gets corrected from its report.

## Honest instrumentation (core requirement)

- Dual clocks always visible in transit: SHIP frame and EARTH frame, auto-units (s→yr).
- Effective velocity in multiples of c. Distance covered / remaining.
- Every transit displays its **time compression factor** (e.g. photon run: 4.25 yr
  compressed into ~35 s → "SIM ×3.8M"). Instant drives show Δt = 0 plus their real
  constraint (spool time, gate dialing, calculation limits).
- Simulation liberties stated on the placard, never hidden.

## Aesthetic

Mission-control brutalism: near-black #04060a, hairline cyan chrome (#7fd4ff), amber
cautions (#ffb454), red alerts; per-exhibit accent color. Crisp 1px lines, no cozy glow
in the UI (bloom lives in the 3D scene only). Type: Michroma (display, sparingly),
IBM Plex Mono (all data), Spectral (placard prose). Microcopy is instructive and flat:
"ENGAGE", "SPOOLING 47%", "GELLER FIELD 81%". Fiction placards may quote canon register;
the app's own voice stays flight-test.

## Architecture (one file, marked sections)

1. `DATA` — EXHIBITS array: all copy, numbers, speed models, accents.
2. `CORE` — renderer, EffectComposer (RenderPass + UnrealBloomPass + per-drive ShaderPass),
   instanced starfield (~40k pts + Milky Way band), camera rig, Proxima arrival set
   (red-dwarf granulation shader, Proxima b, Alpha Cen A/B pair in sky).
3. `SEQ` — state machine per exhibit: READY → SPOOL → TRANSIT → ARRIVAL → SUMMARY;
   each provides update(dt), fullscreen shader uniforms, gauge bindings.
4. `HUD` — DOM overlays: index menu (hangar list grouped BASELINE/FICTION/THEORY with
   log-speed minibars), placard panel (collapsible), gauges, clocks, engage bar.
5. `COMPARE` — log-scale speed chart + travel-time table (Proxima 4.25 ly, TRAPPIST-1
   40.7 ly, galactic core ~26.7 kly, Andromeda 2.54 Mly).
6. `AUDIO` — small WebAudio synth, per-drive cues (photon run is silent — stated).
   Mute toggle.

Keyboard: ↑/↓ browse, Enter engage, Esc back, C compare, M mute.

## Verification

Serve folder over local static server; click through all 12 exhibits via preview tools,
console-error check, screenshot each transit mid-effect. Graphics projects are verified
by screenshots.
