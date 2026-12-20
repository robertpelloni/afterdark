# After Dark — FWBer × bob's game (working name)

**After Dark** (working name — Robert renames it later) is an adult (18+) 3D
social world forked from bob's game: it keeps bob's game's design DNA — the
map/door/portal grammar, event sheets, and the relationship and standing
mechanics — but renders the world as a procedural 3D world instead of pixel
art. FWBer supplies the real-user layer: accounts, the hard immutable 18+
DOB gate, consent records, and the avatar pipeline. Avatars come from the
shared MakeHuman-based character-creator backend (create your own 3D model
of yourself), and the world is where FWBer's relationships actually happen:
relationship and standing progression with other people, and virtual meets,
in-world. At the center of the world sits one fixed, hand-authored district:
**hellven**, Robert's psytrance club world, as the club everyone ends up at.

The point of the fork runs in both directions: building it improves bob's
game's mechanics (the same design, exercised in 3D and at social scale) and
makes FWBer more interesting and fun (its accounts, avatars, and
relationships gain a world to live in).

## Included works

This is a staging repo: pinned references plus design. No build cycle yet.

| Work | Form | Pin / status |
| --- | --- | --- |
| FWBer (`UnitedBeatsLLC/fwber`) | submodule, `refs/fwber` | `9d0bf74fdb8e86a930e935e4594622a525e4d41a` (live HEAD at staging, Dec 19, 2026) |
| bob's game web build (`UnitedBeatsLLC/bobsgameweb`) | submodule, `refs/bobsgameweb` | `04bee61a5ffe2db8ea006a070feb90488d25f408` (live HEAD at staging, Dec 19, 2026) |
| hellven | named, not staged | Robert's psytrance club world concept — the club district's design source. No repo exists yet; nothing to pin. |
| Shared character-creator backend | named, not staged | The MakeHuman-based creator being built inside the FWBer avatar pipeline, kept project-neutral / provider-interface based. After Dark consumes it through that interface. **succubus.red** is a sibling consumer of the same backend. |

## Inherited non-negotiables

These come from the parent projects' canon and are not up for redesign:

- **Hard, immutable, universal 18+ DOB gate** (FWBer canon) — every account,
  no exceptions, reload-proof.
- **Consent records before avatar generation** — no avatar is generated
  without a recorded consent (FWBer avatar pipeline, Phase 0).
- **AI-generated content is marked as AI-generated** — visibly, everywhere it
  appears.
- **Safety review gate on generated avatars** — generated output passes the
  pipeline's safety/review gate before it can be promoted or published.
- **Original native implementations only** — no third-party ROMs, assets, or
  branding; the parents' design is reimplemented, not lifted.

## Stack note

TypeScript / web, one language across both parents: a Three.js renderer over
bobsgameweb's world data on the world side; FWBer is Next.js / TypeScript on
the accounts-and-avatars side.

## Staging status

Staged Dec 19, 2026 on Robert's directive (main chat) under the no-build
rule: pinned reference submodules + this README + the canonical builder
prompt (`BUILDER-PROMPT.md`, `prompts.txt`), nothing built. The pins above
were verified against the live upstream HEADs at staging time and read back
after the push with zero mismatches.
