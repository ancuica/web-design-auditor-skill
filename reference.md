# Reference — web-design-auditor

Supporting material for `SKILL.md`: a worked example of turning one analysis into an audit contract, and a filled scorecard.

## Worked contract — re-animators.net

Extracted from the analysis (texture *"Photocopied metal reliquary"*):

| Dimension | Contract (what the build MUST honor) |
| --------- | ------------------------------------ |
| Palette | Two-tone print shop only: paper off-white + near-black ink + **one** spot blood-red. No gradients, no CSS shadows, red never used for the CTA. |
| Typography | A **kit-bash** of ~5 display faces used *simultaneously* (typewriter / blackletter / gothic / stamp / display). Reject any elegant single pairing. ALL CAPS product names + FAQ. |
| Layout | **Two** grammars coexisting: a flat municipal product grid (no filters/sort) AND a disordered collage. Don't unify them. |
| Imagery | Clinical flat-lay product shots, white bg, **never on a model**; everything else is unhinged scrapbook. |
| Motion | Only a two-image hover swap. No carousel/parallax/cursor/marquee/announcement bar. |
| Iconography | Prop-department logic: mismatched-scale cut-out PNGs pinned per page; one fixed skull-syringe mark. |
| Naming | Products `BAND 'YEAR` all caps; everything else loose. No SEO-bait titles. |
| Voice | Three registers, each to its place: cult-brochure (home/lore), clinical-archivist (PDP), shitposter (sold-out tag, 404). |
| **One move** | The **Lore** collage page that smuggles products inside the décor as clickable cut-outs. **(weight ×2)** |
| Accessibility | `alt` on images, empty `alt` on ornament, keyboard-reachable smuggled links with focus outlines. |
| Posture (keep) | Loose slugs/taunts, mismatched prop scales — intentional, do NOT flag. |
| Posture (fix) | Site-wide `LENGHT` typo; legal/privacy link to an unfinished page — real defects. |

## Example scorecard (illustrative)

```
# Design Fidelity Audit — local build vs re-animators-analysis.md

## Verdict
Faithful to the texture overall; palette and voice are on-contract, but the
one move is diluted — the Lore collage exists yet the smuggled products are
visually obvious, losing the "easter-egg" tension.

## The one move
STATUS: diluted
Lore page present (lore.html) with 2 product links, but they carry a permanent
red border (lore.html:112) instead of revealing only on hover/focus — the
"indistinguishable until you look" mechanic is lost.

## Scorecard
| Dimension        | Score | Verdict   | Note |
| ---------------- | :---: | --------- | ---- |
| Palette          | 5/5   | MATCH     | #f4f1ea/#0a0a0a/#8a0303; no 4th hue |
| Typography       | 3/5   | DRIFT     | only 2 of 5 faces actually loaded |
| Layout grammars  | 5/5   | MATCH     | grid + collage both present |
| Motion           | 5/5   | MATCH     | hover swap only |
| Voice registers  | 4/5   | MATCH     | 404 shitposter intact |
| The one move ×2  | 6/10  | DRIFT     | smuggle mechanic too visible |
| Accessibility    | 4/5   | MATCH     | focus outlines present |
| Posture fidelity | 5/5   | MATCH     | LENGHT typo fixed; slugs kept |
Overall: 41/50

## Punch list (ordered by severity)
1. [DRIFT] One move too obvious — lore.html:112 — fix: move the red border to
   :hover/:focus-visible only, matching the source's reveal-on-hover.
2. [DRIFT] Type kit-bash incomplete — head of each page — fix: load all five
   named display faces, not two.

## Correctly intentional (do NOT change)
- Loose page slugs and the "Too Late!" taunt.
- Mismatched prop PNG scales.
```

## Notes

- The auditor **reads**; it does not edit. Hand its punch list to a builder/template step to act on.
- Without a browser it cannot certify pixel rendering — it audits markup, CSS values, copy, and structure, and says so.
