# DSCI 220 — lecture sequence, 2026W1

Decided 2026-09-12. **This file is the record. `todoTODAY.md` gets rewritten;
this does not.**

The 2025W1 offering was the first time this course was taught, and its lecture
order was a rough draft. Nothing in it should be treated as considered design —
consecutive decks overlap heavily (04/05, 05/06, 08/09, 17/18, 21/22, 24/25/26,
33/34) because material was carried forward and the source deck was never
trimmed.

## The principle

**All propositional material finishes before predicates begin.**

The order is forced by dependency, not preference:

```
implication ──► propositional inference ──► resolution ──┐
                                                         ├──► predicate inference ──► proofs
predicates ──► quantifiers ───────────────────────────────┘
```

Two independent chains that merge. Implication must precede propositional
inference, because modus ponens is a statement about →. Predicates must precede
quantifiers, because ∀x P(x) needs P(x). Both must precede predicate inference,
which is the lifting of the propositional rules onto quantified statements.

**Predicate inference is the proof template.** "Take arbitrary *x*, assume
*P(x)*, derive *Q(x)*, conclude ∀x(P(x)→Q(x))" is universal instantiation, then
propositional inference, then universal generalization. Lecture 9 opens with
"What is a proof?" and the answer is a thing the course never names.

## The sequence

| | Date | | Content |
|---|---|---|---|
| L4 | Wed Sep 16 | class | Implication · LE Proof · Vocabulary · Converses · Biconditionals · **Validity** |
| L5 | Fri Sep 18 | video | **Propositional inference** — the 8 rule cards, fallacies |
| | | | ⟵ EX1 window closes. **EX1 = propositional logic, entire** |
| L6–L7 | Sep 21, 23 | class | **Resolution** — 74 min of material, so two slots |
| L8 | Fri Sep 25 | video | **Predicates + Boolean masks + quantifiers** — 57 min |
| L9 | Mon Sep 28 | class | **Nested quantifiers** — opens with L8's Code Patterns cell, which the video ran out before |
| | Wed Sep 30 | — | Truth and Reconciliation, no class |
| L10 | Fri Oct 2 | video | **Proofs** — all four techniques. Predicate inference lands here, not L9 |
| L11 | Mon Oct 5 | class | **Proofs review, then the towers warm-up** — Friday's converse, the sudoku worksheet (`activities/lecture-11_activity.pdf`), the direct, contrapositive and contradiction sudoku proofs, and the towers activity. Ended there; everything after towers moved to L12 |
| L12 | Wed Oct 7 | class | **Proof by induction** — towers recap (table filled, the n ≥ 29 step live), skeleton card, geometric sum, sum of squares, your turn. Summations moved to L13 aux |
| L13 | Fri Oct 9 | video | **Trominoes and recurrences** — tromino, You Have Done This Before (HW1, HW2, towers), then sequences and recurrences. Recorded Wed Oct 7 |
| L13 aux | Fri Oct 9 | video | **Summations**, tricks 0–6 — an auxiliary video in L13's slot (`slides/lecture-13_aux_slides.qmd`, id `lecture-13_aux` in additional-resources.csv). Recorded Wed Oct 7. Mod starts L14 |
| L17 | Wed Oct 21 | class | **Binary: an application interlude** — magic cards (5-card deck), place value, binary defined recursively (n = 2⌊n/2⌋ + n mod 2), proof every n has a representation (IH at ⌊n/2⌋), bits(n) recurrence and the bound 2^(bits−1) ≤ n < 2^bits, capacity 2^b and max 2^b − 1 (geometric sum), the trick explained. No sets |
| L18 | Fri Oct 23 | video | **Binary, continued: fixed width** — Python int vs numpy fixed width, overflow as arithmetic mod 2^b, signed range. Replaces the 2025 duplicate of L17. No sets |
| | Sun Oct 11 | | ⟵ **EX2 due.** Window Thu Oct 8 – Sun Oct 11. Covers L6–L10 |

**Lectures past 5 are draft.** L4 and L5 are committed; everything after is a
holding arrangement.

### Why L4 ends on Validity

An argument is valid exactly when premises → conclusion is a tautology. That is
the hinge from implication into the rule cards, and it lands on the tautology /
contradiction concept from lecture 3. It belongs at the end of the propositional
block, not buried mid-inference where it was.

### The video is the overflow buffer

Decided 2026-09-12. Lecture 4 carries ~68 min of material into a 50-minute
class, deliberately. **Whatever is not covered Wednesday moves into Friday's
video.** It is the only lecture whose length is set rather than discovered, so
it is the only place a backlog can be paid down instead of cascading.

Consequence: L5 is 41 min of rule cards plus up to ~18 of overflow, so it sits
at the one-hour cap with no slack. And the recording must happen **after**
Wednesday's class — either Wed 12–1 (the only free hour; releases Wed night
with PE1, matching the announcements slide) or Thu 10–11 (what `_labs.md` says,
but then the slide's "video released by Thursday morning" is wrong).

### Why the rule cards are the video

Eight named rules, each one pattern, already authored as flashcards — the most
expositional material in the course. The three activities that follow them
(Spot the Rule, Build a proof, Design a Trap) need people in a room, so they
anchor the Monday after.

## Deferred

- **Nested Quantifiers** and the Hero/Villain worksheet. Proofs with single
  quantifiers come first; multiples are not on the critical path. The worksheet
  is pages 3–4 of `data/quantifiers.pdf` (recoverable from git; deleted in
  `6ca88a54`).
- ~~Boolean Masks~~ — **no longer deferred.** It belongs immediately after
  Predicates in L8, because a Boolean mask *is* a predicate instantiated once
  per row; the 2025 speaker note on that slide says exactly this. With it
  restored, L8 runs 57 minutes against a 60-minute cap.
- Both are stashed in `slides/_unassigned/_stash_predicates-quantifiers.qmd`.

### A three-stage arc: reduction, then data, then nulls

Decided 2026-09-12. HW1 (week 2) does data reduction **in pure propositional
logic, with no mention of dataframes**, so that the data connection is still
available later as a reveal rather than already spent.

**Stage 1 — HW1, due Sun Sep 20.** Moved out to HW2 on 2026-09-12, when HW1
was running two hours, then moved back on 2026-09-15: the purely propositional
versions belong in HW1, and it is the `-df` versions that carry the data context
into HW2. `2026W1/logic/which-conditions-matter`. Students find
that $P \wedge (P \vee Q)$ ignores $Q$, name absorption, then reduce
$(A \vee B) \wedge (A \vee \neg B) \wedge (A \vee C) \wedge (A \vee \neg C)$
to $A$ by naming four laws. Closes on: a 20-variable truth table needs 1,048,576
rows, so use the laws. Nothing about data.

**Stage 2 — lecture 8, Fri Sep 25.** Boolean masks, straight after predicates.
Reveal that the formula was a filter.
Four conditions per row collapse to one; write both in pandas and run them.
They predicted this in week 2 from the laws alone.

**Stage 3 — BUILT, and travels with stage 1, so it is in HW1 too.** It refers back to
stage 1's reduction, so the two cannot be separated. `2026W1/logic/missing-truth-values`,
kept entirely propositional: T/F/U, no dataframes, so the data reveal is still
unspent. Students build the Kleene operator tables from "answer only when the
known part settles it", find which laws survive, and evaluate the two formulas.
It must stay *after* `which-conditions-matter` in any assessment — it refers back
to that reduction.

**Stage 4 — after stage 2: the data reveal.** U is what a missing value looks
like. Then `2025W1/logic/equivalence-with-nans` shows the other model, where NaN
collapses to False instead of staying unknown.

Verified content behind stage 3, from `references/prairielearn_3vl_logic_prompt.txt`:

- In Kleene 3VL (T, F, U) **De Morgan holds** — both directions — as do double
  negation, commutativity and distributivity. Exactly two classical laws fail:
  **excluded middle** ($p \vee \neg p \equiv \mathsf{T}$) and
  **non-contradiction** ($p \wedge \neg p \equiv \mathsf{F}$). Both give U when
  $p$ is U.
- **Only one of those failures can change a query**, because a filter keeps T and
  nothing else. Excluded middle failing turns an expected T into U — a kept row
  is dropped. Non-contradiction failing turns an expected F into U — a dropped
  row stays dropped.
- Therefore **the two classically-identical formulas behave differently**:

  | | Classically | Under nulls |
  |---|---|---|
  | $(A \vee B) \wedge (A \vee \neg B) \wedge \ldots$ — HW1's | $\equiv A$ | same rows, **safe** |
  | $(A \wedge B) \vee (A \wedge \neg B) \vee \ldots$ | $\equiv A$ | differs at $A{=}\mathsf{T}, B{=}\mathsf{U}, C{=}\mathsf{U}$, **unsafe** |

  HW1's version reduces via non-contradiction; the other via excluded middle.
  That is the whole difference, and swapping $\wedge$ and $\vee$ causes it.
- The sharpest demonstration: `mask = df['age'] > 21`. A row with a missing age
  makes the mask U, so $P \vee \neg P$ is U, and that row appears in **neither**
  `df[mask]` nor `df[~mask]`. Splitting a dataframe in two loses rows.
- **Do not claim De Morgan breaks.** It holds in Kleene and it holds in pandas
  — verified against 2.3.3 with both numpy `NaN` and nullable `pd.NA`. The
  2025 Boolean Masks speaker note says otherwise and is wrong.
- The dtype split is its own lesson: numpy float comparisons against `NaN`
  return **False**, so a missing value is silently treated as "condition not
  met" and the row is *included* by a negated filter. Nullable dtypes
  (`Float64`, `Int64`, `boolean`) return NA and the row is *excluded* by both.
  Same expression, same data, different rows — decided by dtype alone.
- The prompt's `topic: "Logic"` is not a declared topic — use `module-1`.

### Parked, not dropped: the NaN question

`2025W1/logic/equivalence-with-nans` came out of Tutorial 1 on 2026-09-12
because Boolean masks are deferred and unscheduled. **It is not retired — but it
cannot be set until dataframe filtering is taught.**

**Checked 2026-09-12: the question is sound and needs no rewrite.** It is not
about De Morgan — the *slide note* was, and that note was wrong. This question
compares `protein >= 4` with `~(protein < 4)`. Under IEEE 754 every comparison
with `NaN` is False, so both are False at once, and the first filter excludes
that row while the second includes it. The law that breaks is **trichotomy** —
exactly one of <, =, > holds — which is what licenses ¬(a < 4) ≡ (a ≥ 4).

It uses a PrairieLearn workspace, which is more machinery than the other
questions in this bank; budget for that.

It is also the natural predecessor to the 3VL question rather than a duplicate:
here `NaN` **collapses to False** (numpy), there it **stays unknown** (nullable
dtypes). Same missing value, two semantics, chosen by dtype alone.

Timing works: Boolean Masks is lecture 8, Fri Sep 25; HW2 is due Sun Oct 4.
Set HW2 to open on or after Sep 25 so nobody meets the dataframe questions
before the lecture.

## Known consequences

- **EX2 covers L6 through L10.** It is due **Sun Oct 11** (window Thu Oct 8 –
  Sun Oct 11). An examlet covers everything through the end of the *previous*
  week, as EX1 did — "nothing from this week is on it." So L11 and L12 (Oct 5,
  7) and L13 (Oct 9) fall inside the window and are **not** on it. Corrected
  2026-09-27: this file said L6–L12, inferred from the window dates rather than
  from that rule. Five lectures, the hardest stretch so far, against EX1's one
  clean topic.
- **`practice-ex2` releases Sep 30.** Trimmed 2026-09-27 from 66 to **33** — most proof
  questions were one template importing different theorem banks. 8 on
  clauses/CNF/unit propagation (L6–L7), 8 on predicates (L8), 2 on nested
  quantifiers (L9), 15 on the four proof techniques (L10). Existence proofs went to
  `practice-ex3`: L10 has no skeleton card for proving an existential. The L6/L7 gap was real — no drill in
  the bank touched it — so ten were written on 2026-09-26. They generate off
  `pl-ubc-dsci220/serverFilesCourse/unit_propagation.py`, which implements the
  lecture's own loop, so a question cannot drift from what was taught.
- **Proofs start in a video** unless resolution is trimmed to one slot.
- **PE1 → 41 questions**, propositional only. The 19 predicate/Boolean-mask
  questions move to PE2.
- **Tutorial 1 loses `equivalence-with-nans`** — dataframe filtering is now weeks
  away. That leaves 6 questions; if functional completeness also moves to HW1 it
  leaves 3, so new logical-equivalence questions are required, not optional.
- **Functional completeness is taught in no lecture, all term.**
- **Lecture 27 / CFGs has no questions anywhere** in the 446-question bank.

## Still to do

- Resolution needs care — the activity was not set up well last year.
  L6 now ends on clauses and CNF (Sep 20), so Wednesday can go straight to unit
  propagation. The Explore UBC activity itself is still untouched.
- Build the predicate inference deck. No questions for it exist either.
- **There is no stashed predicate/quantifier material.** Checked 2026-09-20:
  lectures 19, 20 and 23 are Sets, Power Sets, and Regular Expressions, and
  their ∀/∃ are incidental notation inside set-builder expressions, not a
  lesson. L8 has to be written.

## L8 opens with the Converses callback

Decided 2026-09-20. `P(x)` notation appears on no slide in lectures 1–8, and
"predicate", "domain" and "for all" appear only in speaker notes. The usual
motivation — *x > 3 is not a proposition until you know x* — belongs on the
propositions list in L1 and was not done there. Putting it into L6 or L7 would
confuse two different ideas, so it opens L8 instead, after resolution finishes.

The hook is already on a delivered slide. Lecture 4's Converses activity has
seven rows; rows 3 and 4 are about a fixed "I" and are genuinely propositions,
while the other five range over a domain. Its speaker note says so and says not
to name it yet. So L8 opens by asking which of those rows were propositions —
the students have already filled the table in and had the intuition, and the
withheld note pays off rather than costing fresh setup time.

## Automata deserve their own three weeks (decided 2026-11-10)

In 2026W1 the inherited L26 packed closure, NFAs, regex-to-NFA gadgets,
0ⁿ1ⁿ, CFGs and a JSON grammar into one class. Cinda: "not fair to students."
This term it is spread over L25 (read, then build DFAs), L26 (closure, NFAs)
and L27 (regex to NFA, then grammars: song titles and JSON). The 0ⁿ1ⁿ argument
moved to L30 (pigeonhole). EX4 tests sets, regex and reading DFAs only;
building DFAs, NFAs and DFA proofs are on EX5.

**For a future term, a three-week unit:**

1. Regex as languages: notation, Pattern Eights, filters (`contains` vs `fullmatch`).
2. DFAs: read first, then build; closure by product; state-invariant
   proofs (induction on length).
3. NFAs and equivalence; limits by pigeonhole (0ⁿ1ⁿ); CFGs as the way past
   them. CFGs call back to the WFF grammar, and the JSON grammar matters for
   data scientists, so both stay.

Coverage to consult: UIUC CS 374 (regular languages, product construction,
fooling sets, CFGs). CPSC 121 uses DFAs for sequential circuits; their PL
questions are in `pl-ubc-cpsc121/`.

**Update 2026-11-15.** NFAs reduced to one slide (they exist; same power as DFAs). Regex-to-NFA gadgets cut: messy and not compelling in 2025; they sit in L27's "From the 2025 deck". Grammars (0ⁿ1ⁿ, WFF callback, song titles, JSON) moved into L26, so L26 is closure + NFA glimpse + grammars. L27 (Wed Nov 18, evaluators visiting) is open.

**Update 2026-11-17.** L26 stopped after the NFA slides, so grammars moved whole to L27 (Wed). Counting re-split so activities stay in person: L27 = grammars + Outfits through the product rule; L28 (Fri video) = melt / reshaping only; L29 (Mon) = permutations, rotation, bracelets, committees, combinations, then stars and bars. L29 is now long: trim after it is taught (overflow-dedup rule).
Then (same day): the counting challenge through Permutations moved into the L28 video too, so it is not thin; L29 starts at Counting under rotation.

**Update 2026-11-18.** L27 taught grammars only. No Friday video in week 11. Counting starts Mon Nov 23 with the Outfits warm-up in person (L28 deck: outfits, product rule, melt, playlist permutations, combinations; far too long, trim after Monday). Schedule shifted: lecture-28..34 move up one slot; lecture-35 (Birthday Problem) is unscheduled until Cinda decides what to cut.
Revised the same day: Cinda records a ~10 min Friday video reviewing the Chomsky hierarchy (L28 deck = those two slides). Schedule back to original slots. Counting starts Mon with L29: outfits, product rule, melt, permutations, combinations, then the adaptations and stars and bars. Far too long; trim after Monday.

**2026-11-22.** No Friday video was recorded for L28 (Chomsky hierarchy). Its three slides (two Chomsky hierarchy slides and The Whole Picture) are copied to the start of L29 as the warm-up, before the Outfits activity. L28's own deck is unchanged, and its recording row stays TBD.

**2026-11-23.** Cinda removed the ACT29 outfit-count PL activity before it released ("I think it's forced"). The Outfits warm-up stays in L29 as a paper-and-talk activity, and the line pointing students to PrairieLearn is gone. Wednesday is open: an escape room for permutations and combinations, and/or the Fitch Cheney card trick (it uses pigeonhole, which is L30, and 3! = 6 orders), are under consideration.

**2026-11-24.** L29 stopped halfway through the melt (Cinda; most students had never seen melt, so the dataframe idea came first). L29 now ends with Product Rule, Wrap Up, and the melt warm-up plus Visualizing Wide to Long. Everything after that (the rest of Counting Rows, Permutations, Combinations, Bending the Rules, Explorations 1–3) moved to the front of L30, before L30's own sock and subset warm-ups and pigeonhole. Nothing duplicated, so nothing was removed. L30 retitled "Permutations, Combinations, Pigeonholes". L30 is now far too long; Wednesday's escape room or card trick, if built, replaces part of it.
Then (same day): Cinda wants L30 to start with the whole Counting Rows section, so the melt warm-up and Visualizing Wide to Long are in both decks on purpose (she goes fast over them on Wednesday).

**2026-11-24 (later).** Cinda: no pigeonhole this week; L30 goes up through balls and bins (Exploration 1, cookie partitions, stars and bars). EX5 covers counting up to there. Pigeonhole and functions practice moved from practice-ex5 to a hidden practice-final. L30 was revealed early (reveal-early.csv) so Cinda could review it.

**2026-11-24 (evening).** Exploration 1: Partitions (cookie counters, Knights of the Round Table, constrained partitions) moved from L30 to the start of L31, the Friday video; L31 retitled "Partitions, Functions and Models". L30 also changed today: melt cut to two slides, Plate Tables activity (4, then 6, then k people), the committee is now 4 from 10 (210), and the two playlist-structure slides were merged.

**2026-11-24 (later still).** Cinda: "we're not going to get to functions and models. we still need to do PHP." L31 (Friday video) is now "Partitions and the Pigeonhole Principle": Partitions, then Pigeonhole Warm-Ups and Pigeonhole Principle moved from L30. Functions and Models moved intact to `slides/_unassigned/_stash_functions-models.qmd`. L30 retitled "Permutations and Combinations"; it still ends with Explorations 2–3 (binomial, multinomial), to be trimmed after Wednesday's class.
Then: Explorations 2–3 (binomial coefficients, multinomials) also moved to L31, between Partitions and the pigeonhole sections ("i'm going to be very lucky to get through perms and combos tomorrow"). L31 retitled "Partitions, Binomials and the Pigeonhole Principle". L30 now ends with Bending the Rules.
Then: the pigeonhole sections moved again, from L31 to the start of L32 (Mon Nov 30), ahead of Feature Spaces. L31 (Friday video) is "Partitions, Binomials and Multinomials"; L32 retitled "The Pigeonhole Principle; Feature Spaces". Pigeonhole practice stays in the hidden practice-final, not practice-ex5.

**2026-11-27.** L30 finished on Wednesday (all of it); L31 (Friday video) recorded in full. Cinda reviewed last year's pigeonhole lecture (2025 `12_wed_php.qmd`, Nov 19) and wants it as Monday's lecture as is: L32 = the Splitting the Data multinomial warm-up, then that lecture (plus the 2026 slide on why DFAs can't do 0ⁿ1ⁿ). She likes the power-set proof warm-up and keeps it. Feature Spaces moved from L32 to the start of L33, now "Feature Spaces; Hashing".
Then: the single 0ⁿ1ⁿ slide became a four-slide "Pumping Lemma Lite" section at the end of L32 (Counting with a DFA, Two Prefixes One State, Pumping Lemma Lite, Regular or Not?), after the 2025 lecture's birthday problem. Cinda: "we're not going to make it to hashing, but that's ok -- it was just filler."

- **Dec 1, 2026.** Monday (L32) finished pigeonhole. Pumping Lemma Lite moved from the end of L32 to the start of L33, before Feature Spaces.
- **Dec 1, 2026.** No hashing in 2026W1 (Cinda). L33's hashing section moved to `slides/_unassigned/_stash_hashing.qmd`; L33 is now "Pumping Lemma Lite; Feature Spaces". L34 and L35 are still hashing decks pending a decision.
- **Dec 1, 2026.** Swap: Functions and Models (un-stashed, plus two new slides on injective/surjective/bijective and pigeonhole as "no injection") follows Pumping Lemma Lite in L33 (Wed, in class). Feature Spaces moved to L34 (Fri video), replacing "Hashing, continued", which joined the hashing stash. Fixed two Feature Spaces errors: the d = 10 row (10,000 distinct points can't fit in 1,024) and 2^20 − 10,000 ≈ 1,038,000, not 990,000. L35 (Mon Dec 7, last class) becomes a game of proofs about functions; not built yet.
- **Dec 2, 2026.** L33 (Wed) stopped at "Check your understanding". "Counting functions {.activity}" and everything after it (counting functions, Courses and Rooms, injective/surjective/bijective, models, volleyball, hypothesis spaces) moved to the start of L34 (Fri video), before Feature Spaces. New first slide of Pumping Lemma Lite, "Two Kinds of Languages" (Venn diagram), from Cinda's in-class annotation, for next year.
- **Dec 2, 2026.** Removed the two "Quick recap" slides from L34 Feature Spaces: Functions and Models now comes right before them in the same video.
- **Dec 6, 2026.** No Friday video was recorded, so L34 (Functions and Models, continued; Feature Spaces) was never taught in 2026W1. L35 (Mon Dec 7, last class) is the "Prove It or Break It" game: Courses and Rooms and the injective/surjective/bijective slide (copied from L34), then three rounds of four claims (finite sizes; ℕ₀, DFAs, rounding and classifiers; composition, with a composition slide before it). The 2025 Birthday Problem deck moved to `slides/_unassigned/_stash_birthday.qmd`. Crib: `planning/lecture-35_crib.pdf` (root repo).
- **Dec 7, 2026.** L35 (last class) played Prove It or Break It, but only got through the first two claims (Round 1, claims 1 and 2). The rest of the deck, cards and crib are ready to use as they are next year.
