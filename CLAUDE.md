# Supplementary Certs — project context

Read this first in any session touching this repo. The global rules in
`/root/.claude/CLAUDE.md` apply here and win over anything below.

**What it is:** the standalone "Full Tile" page for the Command Center's
Supplementary Certs tile (`cyber-warrior-command-center-2.0`), built 16
October 2026 at the owner's request: "Add this to my cyber warrior command
center under the new tile called: Supplementary Certs ... Add this website at
the first one: https://rafikiscyent888.github.io/Physical-Security-and-Resiliency-
... The color of the new tile is Indigo." Same pattern as the other tile pages
(`Under-the-Hood-labs` is the closest): a royal blue page, one tile, its
links, the full footer.

**Decisions (owner, 16 October 2026):**
- Indigo `#4b0082`, picked from three previewed on the real hub (classic
  `#4b0082`, deep `#3730a3`, bright `#4338ca`). Light lettering (12.1:1).
- The hub tile sits last, after Face Off Games.
- The first link reads "Physical Security & Resiliency" (the owner's choice
  of the ampersand) and goes to
  https://rafikiscyent888.github.io/Physical-Security-and-Resiliency-Design-/
  (repo `Physical-Security-and-Resiliency-Design-`, the PSRDM Study Hub). It
  first went up as `.../Physical-Security-and-Resiliency-/`, the address as
  given, which has no site behind it; the owner found it dead and it was
  corrected the same day, once GitHub's Pages deployment for the real repo
  confirmed the address. The check's `wrongurl` plant is that old address.
- Its description is in the site's own words (its README and page meta):
  study guide and test bank for the VA PSRDM, ten chapters, 160 questions.
- The second link, 28 December 2026: **The Hephaestian Chaos**
  (https://rafikiscyent888.github.io/The-Hephaestian-Chaos-/), added once its
  first slice was live, as the plan settled with the owner on 24 December
  2026 set out. The repository keeps its hyphens (GitHub's name) but the site
  never shows them (the owner), so the link reads "The Hephaestian Chaos";
  the check plants the hyphenated name (`chaoshyphens`) and the address
  without its trailing hyphen (`chaosurl`), which goes nowhere.
- The third link, 31 December 2026: **CE Hacker Advanced**
  (https://rafikiscyent888.github.io/CE-Hacker-Advanced/), the tile page for
  the CEH study resources (RafikiScyent888/CE-Hacker-Advanced), added once its
  first site, the acronyms, was live. The owner, 30 December 2026: it "lives
  under the Supplementary Certs tile with its own tile and repos". The site's
  name has no hyphens (the owner); the check plants the hyphenated name
  (`cehhyphens`) and a link straight to the acronyms instead of the tile page
  (`cehurl`). 15 plants.

**Keep in step:** a link added here is added to the hub's tile in the same
sitting (and its `verify/page.mjs` lists), or the Full Tile button sends
students to a different list from the one they came from.

**Checks:** `node verify/page.mjs` (links, indigo tile with light lettering,
footer, AAA on painted pixels desk and phone at rest and hovered, no sideways
scroll); `--plant` runs fifteen planted mistakes, all caught. When a link is
added, add it to `EXPECT`.

## The accreditation pass (20 December 2026)

The owner asked what was next for accreditation and said yes to the program footer on every site ("Yes finish the accreditation",
20 December 2026). Every page was measured as it opens (desk and phone), after every press, with every link and button reached by Tab
and hovered, on a device set to dark, and for the footer, covers, words hidden by the layout, width and outside fetches. Before: 0 of 31 runs under the floor as the page opened and on a dark device, none after presses or with focus and hover; covers, hidden words, width and outside fetches clear. Only the footer failed: the program's words, but in a 512px column. After: the same zeros, and the footer passes.
- **The program footer** in its own navy band, in place of a footer that had the program's words in a 512px column (`footer { max-width:
  32rem }`); the old `footer` rules went with it, since they would have styled the program footer too. The page's own check
  (`verify/page.mjs`) reads the words from `#cwp-footer` now and names the browser where the November rebuild put it; its plants all
  caught (11).

## Checks: `verify/` (need Playwright and Chromium; not needed to run the site)

`bash verify/all.sh` runs the program's tools on every page (see CySA-Sims' and Network-Sims' CLAUDE.md for how each works and was
calibrated), then its own `verify/page.mjs`. Each was shown to catch planted faults before its pass was trusted.
