# After Dark — Design Notes

Design direction recorded for the After Dark fork. Entries here are canon
for future build work; the project is staged (no build cycle yet), so these
are records, not implementations.

## 2026-12-21 — hellven art direction: the pointless censorship bars (OPTIONAL)

Robert's directive (main chat, Dec 21, 2026 ~00:31 EST), verbatim:

> "make hellven have pointless japanese manga style practically-useless censorship bars over everything"

Robert's amendment, same exchange, one word: **"optionally"**.

### What it means

- **The motif:** Japanese manga-style censorship bars — the classic little
  black bars — applied over EVERYTHING in hellven when the mode is on:
  signage, characters, objects, scenery. Nothing in the district is exempt
  from the gag.
- **Optional, player-facing:** the bars are an optional visual mode — a
  toggle the player controls (bars on / bars off). They are not a mandatory
  always-on treatment of the district. *(Mechanism superseded by Robert's
  Dec 21, 2026 implementation ruling below: the bars ship baked into
  hyperporn variants, not as a runtime player toggle.)*
- **The point is that they're pointless:** practically useless by design.
  Comedic, covering essentially nothing — a running visual gag and
  hellven's signature look, NOT an actual content-moderation mechanism.
- **Not the gate:** After Dark's real 18+ gating (the hard, immutable DOB
  gate inherited from FWBer — see README, "Inherited non-negotiables") is
  completely unaffected by this mode, on or off. The bars are an aesthetic
  joke layered on top of the world; nobody should ever mistake the gag for
  the gate.

### Status

Design direction only. After Dark is a staged project and the Dec 20, 2026
hold on blanket build cycles stands — this entry records the direction;
nothing is built from it yet.

### Addendum — party variants, and the standard (Dec 21, 2026 ~00:32 EST)

Robert, same night, verbatim:

> "we can try the party with and without censorship various ways, maybe even the heavily actually-censored porn would still be kinda tacky or inappropriate, but its alo important to set standards that nobody is perfect and novelty is what makes existence exist"

- **Party variants:** hellven party/event presentations can be tried WITH
  and WITHOUT censorship, in various ways. The censorship modes — no bars,
  the gag bars, heavily actually-censored — are themselves variants to
  experiment with, not one settled answer.
- **Robert's reservation, recorded with it:** even the heavily
  actually-censored version would still be kinda tacky or inappropriate.
  The experimentation doesn't launder that; it is noted, not solved.
- **The house standard, in his words:** nobody is perfect, and novelty is
  what makes existence exist — imperfection and novelty are the standard
  for hellven / After Dark.
- **Status unchanged:** design direction only; nothing is built from this
  under the Dec 20 hold.

## 2026-12-21 — hellven censor: implementation ruling — baked into hyperporn variants

Robert's ruling (main chat, Dec 21, 2026 ~04:09 EST), verbatim:

> "the way to do hellven censor is baking them into hyperporn variants"

### What it means

- **Baked in, not toggled:** the hellven censor ships as pre-rendered
  hyperporn variant files with the manga-style black bars in the image
  itself. It is NOT a runtime player toggle or overlay.
- **What this supersedes:** the delivery mechanism in the first entry above
  (optional player-facing toggle). The spirit stands unchanged — bars over
  everything, pointless by design, a gag and never the gate. Trying the
  party "with and without censorship" now means playing the baked censored
  variant versus the uncensored variant; the variant files are the
  experiment surface the addendum describes.
- **Not the gate, still:** After Dark's real 18+ DOB gate is unaffected,
  exactly as before.

### Status

Method ruling only. No generation cycle runs under it: the Dec 20, 2026
hold on new work cycles stands, and producing the censored variants waits
for the hyperporn program's normal queue.

### Design clarification — placement is earnest, size is the joke (Dec 21, 2026 ~06:06 EST)

Robert, verbatim:

> "the bars are supposed to cover nipples and vagina/penis but the joke is they are too small/thin and dont really cover anything"

- **Placement:** where a censor would actually put them — over nipples and
  genitals. The placement is earnest.
- **Size:** comically too small and thin, so they don't really cover
  anything. The size is the joke.
- **Supersession:** this clarified design replaces the scattered-bars
  reading used in the first 30-second hyperporn test (bars sprinkled over
  foreheads, walls, and scenery). That test's placement was wrong; the
  corrected test (hellven-censor-test-30s-v2) puts undersized bars on the
  censor targets themselves.
