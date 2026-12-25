# RRG publishing review, 25 December 2026

Reviewed: the v0.3.4 package, all 26 authored website pages (the generated source-link list was only skimmed), all current
sources, and the live site. Three independent reads: Claude, Astra xhigh, Neon
xhigh. Full outside reviews (local only, not in git):
`docs/evidence/review-2026-12-25/`. **Nothing in the site or sources was
changed during this review.** RRG v0.4.0 was built from it afterwards.

## 1. Verdict

| Question | Answer |
|---|---|
| Is the site fit to be public as an open, speculative draft? | Yes, after the fixes in §5. It is already live, so the errors are live too. |
| Is it ready to announce to scientists as a result? | No. No prediction of its own, no way to measure resonance-fit in advance, no demonstrated double step. |
| Should v0.3.4 ship as it is? | No. Take its mathematics, change some wording, and fold it into one v0.4.0 release. |

All three reviews agree on these answers.

## 2. The v0.3.4 package

| Patch | Verdict | Reason |
|---|---|---|
| 01 edition category | Accept | Applies cleanly; its integration test passes (1/1). |
| 02 sources | Accept with changes | The mathematics is right and fixes real errors in 03 §§24, 28, 30, 32, 39. Ring and quartic examples recomputed independently three times. |
| 03 website, README | Accept with changes | Good carbon cards, README and library text. Adds hedging to Home and leaves the weak force as an afterthought. |

Change before use:
- 01 §1.1: the patch rewrites the passage locked in feedback §11.1. Keep the
  locked text; the condition is already stated just below it. (Neon agrees.
  Astra prefers the patch, because "that order spreads" sounds automatic.)
- Home: drop "Even then it may stay local". The new label (§6) does that job.
- Ring example: say it is about a pattern in space, and that a poor fit fades
  here only because the drive is weak (r = 0.1; it would grow above about 0.31).
- 03 §24: failure of this test rejects the tested model, not all of RRG.

Registering v0.3.4 alone would send 36 readings back for content review, and
v0.4.0 would send most of them again. One release avoids doing that twice.

## 3. What each idea is

### Known science (stated correctly)
- Shape and activity affect each other in particular systems (E07, E08, brain).
- Coupled parts develop collective motion; arrangement changes properties.
- Passive bound things and actively maintained things are different.
- Earlier stars made Earth's heavy elements; the Sun supplies energy later.
- Living things change their surroundings, for better or worse (pH study).
- Some non-living patterns multiply when driven (E10, E11, E20).
- Changing the world is different from changing our description of it.

### RRG's idea (good to publish as RRG's)
- One cycle: rhythm and shape hold each other, last, and open the next step.
- Two roles: become a building block, or change the surroundings. **Strongest idea.**
- A whole acts as one unit while its parts stay active inside.
- Inner and outer resonance as two views of one thing.
- Evolution as a late case of an older pattern.
- A thought as a path through a changing internal geometry.
- An AI built from dynamic modules (the easiest RRG idea to actually test).

### Speculation (keep, but label)
- The first matter came from noise-like motion.
- The four forces have one resonant origin, or were created by earlier levels.
- Gravity, or cosmic expansion, follows from RRG.
- AI begins a new cycle.
- Engineering local laws ("magic"), self-maintaining habitats.

### Weak (say so openly)
- **Resonance-fit is circular**: we call something a fit because it lasted. The
  biggest weakness. It needs a measure taken before the outcome is known.
- **The core cannot fail**: almost any system can be written as R = (G, M).
  Call the core a way of looking; let specific models be what can fail.
- **"Resonance" means something else in physics**: there it is often a strong
  response or a short-lived state. Say this once, early.
- "Strong tendency to spread": no baseline, no measured frequency.
- "Most motion is chaos", "order appears by chance": a picture, not a finding.
- "Successful life shapes its surroundings for itself": it can also harm itself.
- 02 §5 timescale formula: "coordination complexity" is undefined.
- 03 §§26–40: looks more finished than it is; nothing has been calculated.

### Wrong (fix)
See §5, items 1–5.

## 4. What is worth reading

| Mark | Website | Sources |
|---|---|---|
| **Start here** | Home (after fixes), Start, Questions critics ask, Evidence, Related work | 00 core, 01 explanation |
| **Best deeper reads** | Both articles, Background, Recursion, Stability, Molecule, Life and environment | 06 evidence, 08 claims, 05 mathematical model |
| **Worth reading** | Star, Cell, Brain, Carbon, String, First structures, Interactions, Experiments, Uses, Concepts | 04 background (long, repetitive), 07 audit, 02 framework (§§11–17 best) |
| **Reference** | Glossary, Examples index, Technical library | README, change control, manifest, authority, changelog |
| **Needs work** | Water (a ripple is not a resonator, yet it illustrates spreading) | 03 mathematics (until corrected) |

Reviewers differed on Home (Neon: must read; Astra: rework), Water (Neon:
rework; Astra: worth reading) and 02 (Astra: must read; Neon: rework).

Best three: the two-roles idea; the evidence catalogue, which says what was
supplied in every experiment; the honest critics page.

## 5. Fixes, most important first

1. **Forces by size is wrong** (01 §6.1, live). "Physics already knows that each
   fundamental force dominates a different range of sizes" is not true of the
   weak force, and 02 §11 says the opposite. Claude drafted this in v0.3.3.
2. **Helium hydride order is wrong** (01 ladder, 02 §18, live). Neutral helium
   came first, then HeH⁺, then neutral hydrogen. The paper the site cites says so.
3. **Energy line: settled.** The owner's idea was right; approved wording in §10.
4. **Errors in 03**: §§24, 28, 30, 32, 39 (patch 02 fixes these); §16 has a wrong
   sign on escape; §31 describes the scale flow backwards; §33 cites a
   "2026 FRG study" with no reference.
5. **04 contradicts the core**: line 15 calls the background cycle part of the
   core; core §11 calls it an extension. 04 §8 ("only a brief effect"), 04 §10
   ("follows automatically") and 01 §5 (different geometry always means a
   different spectrum) are too strong.
6. **Labels missing** on Home and Start (§6). AI sits on the known-history ladder.
7. **Two broken formulas live**: 04 §9 and §31 show "ightarrow" for an arrow.
8. **Old version labels live**: Library and Glossary v0.3.1, Evidence v0.3.1 and
   v0.3.2. The repository README still says v0.2.1.
9. **The key test stops one step early** (Experiments step 6, 04 §34): to show the
   step twice, the second changed background must also produce something new.
10. Small: heavy elements are building blocks too; Home says RRG "does not claim
    to explain" forces or life's origin while it speculates about both (say "has
    not explained"); raw downloads of 02 (end) and 03 (§39) have damaged
    formatting; the 2018 *Life* paper is by Hordijk and Steel.

Checked and fine: every cited DOI resolves to the named paper; 15 live addresses
respond correctly, including the 404 page; no errors in the four page views opened.

## 6. Labels for visitors

Three words, in text, once per block, never hidden in an accordion:

> **Known science** · **RRG's idea** · **Speculation**

Inside a labelled block the sentence can be direct, with no extra hedging. This
answers §30 and the scientists at once. Also:
- a reading mark on the Contents page: Start here / Worth reading / Reference;
- a short "Where RRG is weakest" section on the Questions page (the first three
  items under Weak above).

## 7. The locked §30 ideas

| Idea | Result | Proposed wording |
|---|---|---|
| Scope | Keep | "RRG proposes that one cycle runs through physics, chemistry, life and mind." |
| Upward direction | Keep, fix the chain (stars form from gas, not molecules) | "Things connect and form something more complex: particles into atoms, atoms into molecules, gas into stars, cells into bodies. The whole acts as one unit at the next scale, with the complexity still inside." |
| Spreading, repeating | Reword. Stars and atoms form again; they do not copy themselves | "What lasts and keeps forming becomes common. Atoms and stars form again and again; life copies itself. The world we see is mostly what holds and repeats." |
| "What cannot spread gets lost" | Drop. Conflicts with core §9 | covered by the line above |
| Inner and outer | Keep | "Inner and outer resonance are one thing seen from two scales: what keeps a unit together, and how the whole unit fits with others." |
| Forces | Reword | Known science: "The weak force changes particles, such as a neutron into a proton. The strong force binds quarks and nuclei. Electromagnetism holds atoms and molecules. Gravity gathers stars and galaxies." Speculation: "All four may be forms of one deeper resonance." |
| Slow weak force, long-lived stars | Keep, narrower | "In stars like the Sun, one weak-force step is so slow that the star burns for billions of years." |
| Only H and He early; stars; Hoyle | Keep. Best new example. Needs a citation | "The early universe made mostly hydrogen and helium. Stars stay hot and dense long enough to make carbon, helped by a resonance in the carbon nucleus." |
| Equilibrium is the opposite of a resonator | Drop. Crystals and molecules persist in equilibrium | none |
| One field, one shared resonance; hadron "resonances" as stable modes | Drop from the main text. Those resonances are very short-lived | at most one line under Speculation |
| Evolution as a late case | Keep | "RRG says the pattern is older than life. Evolution is its living form." |
| Urge to multiply as the engine | Reword. Non-living things have no urge | "Long before life, what held and repeated was already becoming common. Life added copying and inheritance." |
| Evolution's dead end; RRG explains the first cell | Drop. RRG has no mechanism for it | "How chemistry became the first cell is unsolved. RRG asks whether the same cycle leads there." |
| Honest limit | Keep | "The earliest steps may never be checked directly. RRG stands or falls on the levels we can test." |
| Energy line (locked §11.7) | Settled | Approved wording in §10. |

## 8. Proposed plan: one release, v0.4.0

1. Sources: patch 01, patch 02 with the changes in §2, fixes 1–5, 7, 9, 10, and
   the §7 wording. Locked core unchanged.
2. Website: labels, reading marks, "Where RRG is weakest", patch 03 without the
   extra hedge, forces and version fixes, Water page repair.
3. Codex implements, one recheck, Claude acceptance, focused checks, then publish
   on the owner's go.
4. Afterwards, before any announcement to scientists: one small calculation with
   a fit measure fixed in advance (03 §17 simulation or the AI benchmark).

## 9. Not checked

Full papers behind the evidence cases (only that they exist and match by title),
a full site build with all patches combined, and any new nuclear-physics citation.

## 10. Final wording after the second review (replaces the proposed wording in §7)

Astra and Neon checked these texts against the sources, and their last small
corrections are merged in below. The merged sentences were not sent back a third
time. **Awaiting the owner's yes.**

**Known science**
- Forces: "Forces can overpower each other. A small magnet lifts a paperclip against the pull of the whole Earth. But squeeze enough mass into a small enough space and gravity wins: it collapses into a black hole, and nothing we know can stop the collapse. The strong force holds nuclei together. Electromagnetism holds atoms and molecules together. Gravity gathers planets, stars and galaxies. The weak force changes particles, such as a neutron into a proton." (Replaces the "dominates a different range of sizes" paragraph in 01 §6.1.)
- Building up: "Parts combine into larger things: particles into atoms, atoms into molecules, gas into stars, cells into bodies. The new whole can act as one unit while its parts stay active inside."
- Sun: "In stars like the Sun, the main fusion chain starts with a very rare step: two protons join, and the weak force turns one of them into a neutron. That slow start helps the Sun shine for billions of years."
- Carbon: "The early universe made mostly hydrogen and helium. Later, the hot, dense cores of stars made carbon from helium, helped by a nuclear resonance: an energy level in carbon at just the right place." (Needs a primary citation.)
- First molecule (01, 02 §18): "Neutral helium formed first. Some of it joined with protons to make helium hydride (HeH⁺), thought to be the first molecule. Most hydrogen became neutral later. These steps overlapped."

**RRG's idea**
- Cycle: "RRG proposes that one cycle runs through physics, chemistry, life and mind."
- Scales: "A new scale appears when parts hold together as one lasting unit. RRG proposes that what fits and lasts there can become a building block, change its surroundings, or both, and so open the next scale."
- Common: "What lasts or keeps forming tends to become common. Stars form again and again, and life copies itself. RRG sees one pattern in both: the world we see is mostly what holds or repeats."
- Inner and outer: "Inner and outer resonance can be two views of one thing. When two atoms fit together, that fit is outer for each atom, and inner for the molecule they make."
- Evolution: "The pattern is older than life. Evolution is its living form. Long before life, what held and repeated was already becoming common. In living things, copying passes traits to the next generation."
- First cell: "How chemistry became the first cell is unsolved. RRG asks whether the same cycle leads there."
- Limits: "The earliest steps may never be seen directly, only through the traces they left. RRG must be judged on the levels we can test, and success there supports only those levels."

**Speculation**
- Forces: "All four forces may be forms of one deeper resonance."
- Pairs: "RRG starts from a pair: shape and activity, each shaping and supporting the other. Physics has deep pairs too: electricity and magnetism, space and time, matter and the shape of spacetime. Could one principle explain them all? Nobody knows yet."

**Energy text, approved by the owner on 25 December 2026:** "Everything moves, and nothing moves without energy: vibrating, rotating, resonating. It needs a constant supply of energy to keep going only when something resists. Every resonator lasts for a time. Some hold on their own for billions of years; others last only while energy keeps flowing through them."

## 11. What RRG must prove, in order

1. Fit measured before the result is known.
2. One structure changes its surroundings so that a second, different one forms, twice in a row.
3. A group can be treated as one unit with a small, stated error.
4. The same rule works in a second kind of system without being retuned.
5. A prediction that existing theories do not already make.

First step (Claude, Astra and Neon agree): the 03 §17 simulation, starting with
256 units, with the fit measure and the failure conditions written down first and
a control run where structures cannot change their surroundings.
