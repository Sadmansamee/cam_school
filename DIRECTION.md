# Cambridge Regional School: direction

## Brief (self-authored)

The owner asked for a full, modern revamp and allowed a new palette, without
answering the Step 0 questions, so this brief is **self-authored**. No paid
image credits are used.

1. **What:** the public website of Cambridge Regional School, a school in
   Khidirpur, Kuliarchar, Kishoreganj (Bangladesh), with an office in Uttara,
   Dhaka. Three pages: home, board of management, contact. Static, on GitHub
   Pages.
2. **The one job:** in ten seconds a parent understands this is a real
   school in Kuliarchar, running since 2009, and knows how to reach it
   (phone first: that is how families here make contact).
3. **Feel:** rooted, proud, calm. References from outside the web: the haor
   wetlands of Kishoreganj at dawn, an embroidered blazer crest, a ruled
   exercise book (khata).
4. **Assets:** the crest (`cam_logo.png`, transparent PNG, navy ring, gold
   crown, open book reading TRUTH, "since 2009"). No photos of the campus,
   students or staff. Real copy: addresses, four phone numbers, one email,
   seven board members, founding year 2009. Stack: plain HTML/CSS/JS.
5. **Image generation:** not used (no consent to spend credits).

## Current

- **Slop faces:** close to the Launch Page structure (centred hero, slogan,
  one CTA, three icon feature cards, stats strip of round numbers, dark
  footer). Playfair Display + Inter (both default reach). Font Awesome icons
  in tinted circles. Inline styles everywhere. Fade-up hides cards until JS runs.
- **Works and must survive (keep list):**
  - [ ] the crest, and its navy + gold as brand equity
  - [ ] the name "Cambridge Regional School"
  - [ ] founded 2009
  - [ ] three pages: Home, Board of Management, Contact (same URLs)
  - [ ] all seven board members with their exact roles
  - [ ] Head office: Khidirpur, PO Nalbaid, PS Kuliarchar, District Kishoregonj, 2340
  - [ ] Dhaka office: 606A, House 11, Road 2/C, Block A, RUAP Sector-18, Uttara, Dhaka 1230
  - [ ] phones 01715 199 377, 01787 481 134, 01320 929 195, 01622 175 981
  - [ ] admin@cambridgeregionalschool.com
  - [ ] the mission lines (world-class education, curiosity, character)
- **Unknown / decisions for the owner:**
  - "500+ students", "50+ faculty", "100% success rate": are these current
    and true? The redesign keeps 500+ and 50+ in a sentence and drops
    "100% success rate" from the page (an unverifiable round claim reads as
    fake). Owner to confirm.
  - Curriculum (Cambridge/English medium, national, both?), classes offered,
    admission season: not on the old site, not invented here.
  - Real photos of the campus would be the single biggest upgrade.

## Category default refused

Bangladeshi private-school sites share: a navy or maroon header, a photo
slider of an assembly, "Welcome to …" headline, a notice-board ticker
(marquee), three icon cards (Mission / Vision / Values), a principal's
message with a portrait, a big dark footer. Colour cliché: navy + gold or
maroon + gold. Slop faces this brief falls into: the Launch Page (centred
hero, icon cards, stats strip) and the Paper Edition (serif + warm paper +
italic accent word, "heritage" feel).

## Three concepts

- **A (nature/place):** "Cambridge Regional School is the haor at first
  light." Kishoreganj is haor country: wide water, villages on raised land,
  a boat crossing at dawn. Ground: colour field (dawn sky and water bands).
  Type: Archivo at expanded width. Richness: illustration (engraved SVG
  landscape). Accent: orange (the sun). Grammar: scroll-story. Motion:
  engraving with one boat drifting.
- **B (object):** "Cambridge Regional School is the crest stitched on a
  blazer pocket." Ground: dark navy wool. Type: Bodoni Moda (serif). Richness:
  3D object (the crest as a stitched patch that tilts with the pointer).
  Accent: gold/yellow. Grammar: poster. Motion: 3D card tilt.
- **C (printed):** "Cambridge Regional School is a ruled khata on the first
  day of term." Ground: light (white ruled page, blue rules, red margin).
  Type: Bricolage Grotesque (grotesque). Richness: shape (rules, margin,
  hand-drawn underline). Accent: red (margin red). Grammar: document.
  Motion: line-art draw-on.

## Choice

**A wins: "Cambridge Regional School is the haor at first light."** It is the
only one that could not belong to another school: the place is the evidence.
Merged in from B: the real crest, shown large and still on the leadership
page, and the brand navy kept as the ink colour.

- **B lost:** navy + gold + serif is exactly the category's colour cliché and
  the "heritage" face; beautiful, but every school crest site looks like it.
- **C lost:** the khata is clever but generic to any school anywhere, and it
  is the paper-and-ink rut.

Round-1 bug seen in A: copy overlapped the water (2.5:1). Fix: the scene is
in flow below the copy, never under text.

## Tokens

- `--dawn #f4d7b4`: the sky at first light over the haor (hero and contact ground).
- `--dawn-2 #f9ead6`: the paler sky high up (page ground between scenes).
- `--water #dbe6e8`: still haor water in the morning (curricula section ground).
- `--bank #1e2c37`: the tree line on the far bank (leadership ground, dark).
- `--ink #14213d`: the crest's navy, used as text, never as a big field.
- `--ink-2 #3d4863`: secondary text (≥4.5:1 on dawn, dawn-2, water).
- `--sun #e2632a`: the sun. Accent with one job: marks "where you are" and
  "act now" (active nav, phone numbers' highlight, the sun itself).
- `--sun-ink #9c3a12`: sun hue darkened for small text on light grounds.
- On `--bank`: text `#f3ece0`, secondary `#c3cbd3`.
- No dark mode: declined on purpose (the scene is a dawn). `color-scheme: light`.
- **Type:** Archivo (variable, width 62–125), because at 125% width and
  heavy weight it reads like the hand-painted lettering on a river boat's
  hull, seen across water; at 100% it is a sober text face. One family.
  Scale: display clamp(2.5rem…5.25rem), h2 clamp(1.9…3.1rem), h3 1.375rem,
  body 1.125rem, small .9375rem, meta .8125rem.
- **Space:** 4, 8, 12, 16, 24, 40, 64, 104, 160. **Radius:** 4px on buttons
  only; everything else square. **Grid:** 12 columns, max text 62ch, scenes
  full bleed.

## Richness: art direction

One hand of flat SVG engraving: flat colour bands for sky, bank and water;
water drawn with fine horizontal hatching in bank colour; the sun as a flat
disc with broken reflection strokes; one wooden boat (nouka) with a square
sail in ink. No gradients, no people, no buildings we cannot show.

## Grammar (scroll-story) and pages

Home: 1 who are you and where (hero + scene) → 2 what do you teach
(curricula + mission, on water) → 3 who runs it (principal, vice principal,
link to leadership, on bank) → 4 how do I reach you (campus, Dhaka office,
phones, on dawn). Leadership (board.html): school leadership, then board of
management, crest seal. Contact (contact.html): phones first, then
addresses, email, map link.

## Signature

**The sun rises as you scroll the first screen.** Trigger: scroll from 0 to
one viewport. Frames: the sun disc starts half below the far bank, rises
60px to fully clear it; its reflection strokes lengthen; the boat drifts
across the water on its own 40s eased loop. Easing: scroll-linked (linear to
scroll by definition), the boat `cubic-bezier(.45,.05,.55,.95)` alternate.
Reduced motion: sun fully risen, boat still at centre-left. No JS: CSS
scroll timeline under `@supports`, otherwise the risen still frame.

## Voice

Talks like the school office on a good day: plain, warm, exact about where
and how to reach us. No slogans.

## Content

**Nav:** crest · Cambridge Regional School · Home · Leadership · Contact.

**Home**
1. H1 "An international school in British and Canadian curricula".
   Sub: "On our permanent campus in Khidirpur, Kuliarchar, Kishoreganj, since
   2009. Our Dhaka office is in Uttara." Action: "Call the school
   01715 199 377" (tel). Link: "See all contact details".
2. (water) H2 "What we teach for". Body: "A world-class education close to
   home." Three lines as type, no icons: Intellectual curiosity · Critical
   thinking · Character, each one sentence from the old mission copy.
   Fact line: "More than 500 students and 50 teachers." (owner to confirm)
3. (bank) H2 "Who runs the school". Principal Hafsa Noor · Vice Principal
   Nushrat Begum. Link "Meet the board of management".
4. (dawn) H2 "Visit or call". Permanent campus address, Dhaka office
   address, four phones, email.

**Leadership (board.html)** H1 "Leadership". School leadership: Principal
Hafsa Noor; Vice Principal Nushrat Begum. Board of management: Chairman
Professor Mohammad Farooque; Vice Chairman Ms Nasima Akhter; Chief Adviser
Sadman Samee; Managing Director Mr Amir Hamza Bin Farooque; Academic
Director Ms Anika Jahan; Finance Director Hafsa Noor; Executive Director
Ms Nushrat Begum. Crest seal beside.

**Contact** H1 "Contact the school". Phones (4, tap to call), email,
Permanent campus, Dhaka office, "Open in Google Maps" links.

Owner decision: the list spells the Vice Principal "Nushrat" and the
Executive Director "Nusrat"; written as "Nushrat" in both places (matches
the old site). Confirm.
