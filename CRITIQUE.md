# Critique log: Cambridge Regional School redesign

The same critic agent judged both rounds. The rubric is in hokage web-designer `references/critique.md`, plus a Fidelity line because this is a redesign.

| # | Line | R1 | R2 |
|---|---|---|---|
| 1 | Concept on the page | 3 | 4 |
| 2 | Not the category average | 4 | 4 |
| 3 | Not a slop face | 4 | 4 |
| 4 | First screen | 4 | 4 |
| 5 | Typography | 4 | 4 |
| 6 | Colour | 4 | 4 |
| 7 | Richness | 3 | 3 |
| 8 | Structure and rhythm | 3 | 4 |
| 9 | Craft | 3 | 3 |
| 10 | Responsive | 3 | 4 |
| 11 | Everyone's computer | 3 | 4 |
| 12 | Signature | 3 | 4 |
| 13 | Screenshot test | 3 | 3 |
| 14 | Fidelity | 5 | 5 |

Round 2: **done by the stop rule.** 10 of 13 lines score 4 or above, none is below 3, and the scan and matrix show 0 FAILs on all three pages.

## Round 1 → 2 changes
- The haor strip (bank, hatched water, glints) now ends the header on Leadership and Contact. The sun sits higher on each page, as if later in the morning.
- Signature:
  - The sun starts as a sliver and rises over 600px of scroll, and the glints grow as it rises.
  - The boat drifts further and has a wake.
  - Faint sky hatching thickens toward the horizon.
- One left edge: section content starts at the page padding.
- The hero scene's overlap is capped, so the bank stays below the call button at 1920×960. The button no longer breaks mid-phrase.
- The Leadership crest moved into the header. Labels are now 16px, and there is spacing above the Home email.
- "world-class" is removed from the copy.

## Declined
- **Reuse the Contact "Call" rows for the Home numbers.** In a three-column block, tall rows would make that column three times taller than the address columns. Each number is already a large tap target. The critic accepted this.

## Fixed after the last round, not rescored
1. The right edge matches the nav and footer: section content runs to the page padding on both sides.
2. Leadership below 640px: the crest sits at 64px above the heading, and the intro runs full width.
3. Home boat below 640px: the drift range is narrower, so the bow is never cut at the left edge.
4. Richness:
   - Sky hatching is raised to 12% ink.
   - The lower third of the sun is hatched.
   - The triangle trees are replaced with hijal trees standing in the water. On Home they sit right of the copy, so they never sit behind the call button.
5. Contact:
   - The phone block's padding is cut to 40px.
   - The sun is lowered so the bank clips its base.

Verified after these fixes: the scan and matrix show 0 FAILs on all three pages, and I checked the 390 and 1440 renders by eye.

## Scan warns answered
- **"No action in the first screen (outside the nav)" on Leadership and Contact.** This is deliberate. Contact's phone numbers start right after the header strip. Leadership is an information page, and its action is the nav Contact link plus the footer link. On Home the call button is in the first screen at 390 and 1440.
- **The impeccable hook's "cream palette" on index.** This is deliberate. Dawn #f4d7b4 is the concept's sky (the haor at first light), not a default off-white. The ground changes band by band: dawn, water and bank.

## Not verified
- Firefox and Safari engines (not installed).
- ClearType on real Windows, real devices, and screen readers.
- Scroll-timeline is Chromium-only for now. Other browsers show the still frame with the sun up.
