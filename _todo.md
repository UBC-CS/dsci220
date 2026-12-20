# DSCI 220 2026W1 — to do

Not published (Quarto ignores `_`-prefixed files).

## practice-ex3 — before it releases Wed Oct 21

Deferred 2026-09-27. Give it the pass practice-ex2 got:

- [ ] **`triesPerVariant` is set nowhere** except the Existence proofs zone, so
      PrairieLearn gives one try per question. Practice sets get 10.
- [ ] **72 questions.** Trim to one per format and technique; many are one
      template importing different banks, as in practice-ex2.
- [ ] **Unscoped theorem draws and all-or-nothing grading** in the Week 5–6
      questions: 7 and 13 of 32 when last counted. `proof_scope.ex2_pool` is
      scoped for EX2 — by EX3 mod is taught, so it needs an EX3 scope.
- [ ] The six existence-proof questions moved in from practice-ex2 need a
      lecture to stand on. L10 has no skeleton card for proving an existential.

## Lecture 1 — taught Wed Sep 9, keep for next year

- [ ] **Check Packet 12's fact slip.** If it says *"all spade cards are even"*,
      swap it — the only spade is Q♠ and a Queen is neither even nor odd. This
      is the only real defect in the set.
- [ ] Tell them roles come from the **colour of the card you draw**, and that
      counting the reds gives the number of Tricksters. Never written down
      before; the game does not work without it.
- [x] ~~Teach from `draft-01` rather than `lecture-01`.~~ Done; `draft-01` was
      copied over `lecture-01` afterwards.

## Equivalence proofs are too tedious

Noted 2026-09-12. All three `Equivalence_Proof--*` questions share one 30-line
proof panel: every line needs an expression **and** a law from a dropdown, so an
8-step proof is ~16 inputs. Tutorial 1 has three of them.

They differ only in which pair they draw from the 73 in
`serverFilesCourse/equiv_proofs.py`:

| | draws from | steps min/median/max |
|---|---|---|
| `Level01` | **all 73, unfiltered** | 2 / 8 / **20** |
| `Level02_copy1` | Medium only (31) | 5 / 8 / 14 |
| `Bonus--Discussion` | one hardcoded pair, with → and ⊕ | fixed, hardest |

- [ ] **Build `Equivalence_Proof--Level00`.** An Easy band already exists — 24
      pairs, median 5 steps, shortest 2 — and **nothing draws from it.** Copy
      `Level01/` and add the filter `Level02` already uses:

          while eqv_exps.hardship != "E":
              eqv_exps = random.choice(equiv_exp_list)

- [ ] **`Level01` is mislabelled.** It filters nothing, so the nominally
      introductory question can hand a student a 20-step Hard proof. Either
      point it at "E" too, or rename it so the numbering means something.
- [ ] **Rethink the grading — Cinda wants to do better here.** Read
      `Equivalence_Proof--Level01/server.py`. Four problems, in order of how
      cheap they are to fix:

      1. **Three different errors give identical text.** The code computes
         `other_law` to distinguish "your step is legal but you named the wrong
         law" from "that step is not a legal move", then prints the same string
         for both, and for a missing law name. The information is already
         there and thrown away. Cheapest fix, biggest payoff.
      2. **No partial credit.** Every failure path sets `data["score"] = 0` and
         returns. Seven correct steps out of eight scores zero.
      3. **Aborts on the first error** — "rest of the expressions were not
         graded" — so debugging is serial: submit, fix one line, submit again.
      4. **One feedback slot for the whole question.** `data["feedback"]["ans"]`
         is overwritten, so nothing marks the offending line; the student reads
         "Expression 5" and counts down the panel.

      Worth considering alongside: partial credit per line would change what
      "tedious" means. Sixteen inputs is less punishing when they are not all
      staked on the last one.

      **Update 2026-12-20, from student issues at the end of 2026W1** (`Equivalence_Proof--Level00`,
      which already grades per line). Two more problems:

      5. **DM and DNEG disagree about double negation.** `checkDM`
         (`serverFilesCourse/equivalence.py:317`) calls `removeDoubleNegation`
         on both sides, so a DM line may silently drop a ~~. `checkDNEG` accepts
         only one ~~X ≡ X per line. One student went ~(~b ^ ~a) → (~~b v ~~a)
         by DM, then (b v a) by DNEG, and lost the DNEG line because it removed
         two double negations. Going straight to (b v a) by DM would have been
         marked correct. Another student's DM line ~(~r v ~q) → (r ^ q) was
         accepted for the same reason. Pick one rule: either DM stops absorbing
         DNEG, or DNEG may remove several ~~ in one line.
      6. **One invalid line costs half the question.** Any invalid line drops
         the score to 10% per valid line, capped at 50%, even when the proof
         reaches the target. A student who compressed
         (q^r)^(q^p) → q^(r^p) into one line labelled DIST (really ASS, COM
         and I) got 50% for an otherwise complete proof. Consider a fixed
         deduction per invalid line when the proof is finished.

- [ ] **All three declare `"topic": "Module 02"`**, which is not in
      `infoCourse.json` (it lists `module-1`…`module-9`). The sync tolerated it,
      but they are the only questions in the repo with an undeclared topic.

## 🔴 Lecture 3 announcements slide — verify before Monday

Added 2026-09-12. Four claims on it are inferred, not known:

- [ ] **"bring a laptop"** — assumed, since Tutorial 1 is a PrairieLearn
      assessment. Never actually stated anywhere.
- [ ] **Section times and rooms** come from `_labs.md`, not from the schedule.
      `data/schedule.csv` has `tutorial-01` in the `First` slot, which resolves
      to Monday — wrong, and already listed under Website below.
- [ ] **"HW1 is due Sunday, Sep 20"** — the date is right but HW1 does not
      exist. Either build it or pull the bullet.
- [ ] **EX1 Sun Sep 27** is `exam-01` in `schedule.csv`, so the date is solid,
      but the PrairieTest enrolment link for 2026W1 is unknown. Lectures 4 and 5
      still carry the 2025 one (`prairietest.com/pt/student/course/12361/...`),
      which is dead.

Deliberately left off: today's Activity 3, since the LE Practice slide covers it.

## HW2 — due Sun Oct 4

- [ ] **Put `2025W1/logic/equivalence-with-nans` here.** Pulled out of Tutorial 1
      on 2026-09-12 because Boolean masks moved to lecture 8 (Fri Sep 25) —
      parked, not dropped. It is the payoff for the De Morgan work: the law
      holds, but pandas is three-valued, so `NaN` breaks the precondition that
      every proposition is True or False. By Oct 4 they will have had the
      lecture.

## HW1 — DONE

Built 2026-09-12, opens Sun Sep 13 23:59, due Sun Sep 20. 7 questions, 10 pts,
entirely propositional. Two new questions written for it: `wff-structure` and
`missing-truth-values`; `which-conditions-matter` too.

- [ ] `homeworks/homework-01_homework.qmd` is still a stub — no link, no problem
      list. Same for HW2–HW5 (due Oct 4, Oct 25, Nov 8, Nov 29).


## Canvas

- [x] ~~Create the Canvas homepage, then publish the course.~~ Done — course
      191848 is live, so the sidebar, syllabus and recording links all resolve.

## PrairieLearn

- [x] ~~Publish the 2026W1 course instance.~~ Published 2026-09-09 23:14.
- [x] ~~Re-date Activity 1.~~ Full credit now runs to Sun Sep 13.
- [ ] **Check students can enrol.** `selfEnrollment` was removed from
      `infoCourseInstance.json`, so joining now depends on PrairieLearn's
      default. Worth testing with a student account before Friday — it is how
      they get in during class.
- [ ] Lecture 1's "Before Friday" slide still says the activity "will be posted
      on PrairieLearn" — now stale, since it is live and done in class Friday.
- [x] ~~**PE1–PE5.**~~ Done 2026-09-12. Marko's nine week-based sets were
      consolidated into five examlet-based ones (`practice-ex1`…`5`), all with
      release windows — Wednesday of week *N*−1 at 23:59, alongside that week's
      video. His nine originals are left in place with no access rules, as his
      working material.
      - [ ] **PE5 is thin** — 16 questions, all carried from 2025W1, because
            Marko's sets stop at week 10. It covers weeks 11–12, which include
            NFAs and CFGs, and it has nothing for either.
      - [ ] **No practice for week 7**, which sits inside EX3's window.
      - [ ] **Marko's 151 new questions are unreviewed.** None are in a graded
            assessment — every graded question in 2026W1 is Cinda's or Joe's —
            so the exposure is zero for now. Review is gated by release: PE1 50
            new, PE2 68 (all his, none vetted — the pressure point), PE3 37,
            PE4 11, PE5 0.

- [ ] Port the 2025W1 tutorials, examlets and practice sets into the 2026W1
      instance — it currently holds only Activity 1.
- [ ] Fill in per-assessment links in `data/additional-resources.csv`; the exam
      rows all point at the course instance rather than individual assessments.

## Website

- [x] ~~Merge PR #1.~~ Done.
- [ ] Tutorials are modelled in the `First` slot, which resolves to Monday. The
      real sections are Tue 2–4, Tue 4–6, Wed 1–3, Wed 3–5.
- [ ] Recording links are placeholders pointing at the Canvas course.

## Next year

- [ ] **Grouping.** Forming groups of exactly six cost time and did not really
      work. Groups of 4-6 all solve, so hand one envelope per block of adjacent
      seats and deal one card per person present. See the lecture-1 lesson plan.
- [ ] **Counting on data frames: teach it, then assess it.** The 2026W1 final
      had a synthesis question, `questions/2026W1/final/how-many-rows`, that was
      cut the day before the exam: two of its four parts used a
      `merge(how="cross")` and a seaborn corner `pairplot`, and neither was ever
      taught. Melt was taught (L29–L30 warm-up, product rule). For next year,
      either teach the cross join (it *is* the Cartesian product, and the product
      rule counts its rows) and "how many scatter plots" (C(m, 2)) in the
      counting lectures, or rewrite the question around what is taught: melt,
      outfits (product rule, L29), playlists (P(n, k), L30), committees
      (C(n, k), L30). The question folder is still there and checks over 1,000
      variants.
- [ ] **Split `prove-or-break` into two questions** once functions get more
      than the last day of class: the counterexample part (claims vs. diagrams
      D1–D4) and the fill-in proof. Kept as one [10,4] question on the 2026W1
      final so content from the last class day did not carry too much weight.
- [ ] **Replace or rework `regexdfa/Regex_to_DFA--Level02`.** Cinda, after
      grading the 2026W1 final: too convoluted, and poor value for the time.
      Students fill in every edge label of a drawn DFA, and `grade()` rebuilds
      the DFA and checks that it is equivalent to the regex, so the score is 1 or
      0. It was fine on this final (89%, median 5.4 min, against 69% and 5.5 min on
      EX5), but one slip costs the whole question. Options: a smaller machine;
      a question that gives most of the machine and asks for a few labels; or
      partial credit that compares each label with the key (which can mark down
      a correct but different machine, so look at the variants first).

## From the TA meeting, 2026-09-11 (Perrie and Noah; Marko away)

- [ ] **Report the scrolling bug** hit while giving Marko student-data access
      for the term. Note where it happened (PrairieLearn? Canvas?) and what the
      page was doing, while it is fresh.
- [x] ~~Lab section assignments.~~ **L1C is cancelled.** Remaining:

      | Section | Day | Time | Room | TA | Enrolled |
      |---|---|---|---|---|---|
      | L1A | Wed | 1–3 | SPPH 143 | **Marko** | 24/26 |
      | L1D | Tue | 2–4 | ORCH 3002 | **Noah** | 26/26 (full) |
      | L1B | Tue | 4–6 | ORCH 3002 | **Perrie** | 17/26 |

- [ ] **Re-home L1C's 5 students.** L1D is full, L1A has 2 spaces, L1B has 9 —
      so they fit, but 3 of the 5 must take the Tue 4–6 slot.
- [ ] **Marko's section loses Tutorial 3.** Week 4's Wednesday is **Sep 30**,
      the National Day for Truth and Reconciliation. With L1C gone, L1A is the
      only Wednesday section, so Marko's 24 students get 9 tutorials to the
      Tuesday sections' 10. Options: skip Tutorial 3 for everyone, run it async
      for L1A, or hold that week's content back from assessment.
- [ ] **Articulate hours of engagement** — what each TA is expected to spend
      where, against their appointment hours. Settled so far:

      | | |
      |---|---|
      | Lab section | 2 hrs/week × 10 tutorial weeks (9 for Marko — Sep 30) |
      | Office hours | by appointment, all three |
      | Piazza | **primarily Cinda**, not a TA duty |
      | Weekly async video | unassigned — 13 of them, see below |
      | Marking | not yet discussed |
      | Prep / meetings | not yet discussed |
- [ ] **Who helps with the weekly video** — the async Friday recording, needed
      every week from Week 2 (13 of them). Currently nobody is named.

## Lab development

- [ ] See `_labs.md` — process, where materials live, and the per-lab tracker.
      Lab 1 is Cinda's. Six of the ten are new builds; only four exist from
      2025W1.

## Promotion

- [ ] **Advertise the DSCI Instagram** (Jayden's). Need the handle. Candidate
      places: the Canvas front page, a Lecture 1 announcement slide, and/or the
      website sidebar under Resources. Not a course-content link, so probably
      Canvas + a slide mention rather than the schedule.

## Question bank

- [ ] **Fix `sets/Powerset--Level02` — not until 2026W1 marks are submitted.**
      Cinda, 2026-12-20, while handling issues: the feedback isn't good, and some
      wrong answers are marked "invalid" when they should be graded and lose
      points. Leave the question untouched until term marks are in, so nothing
      regrades.
- [ ] **`regexdfa/Regex_NFA_Equivalent--Level02`: the inset images are
      unreadable.** Cinda, 2026-12-20: when the question loads, the small
      machine diagrams in the options render at too low a resolution to read.

## 🌳 A real parse-tree question — for practice and the examlet

Noted 2026-09-13. **Nothing in the course assesses parse trees.** Lecture 3 draws
two at the board and that is the whole of it. HW1's `wff-structure` even tells
students "deciding whether a string is a WFF requires that you build the parse
tree" and then never asks for one — its parser is grading infrastructure they
never see, and everything it asks is *generation*, not parsing.

Elements available (usage counts in this repo): `pl-order-blocks` **33**,
`pl-matching`/`pl-matrix` 7, `pl-drawing` **0** anywhere in any of the three
courses. So order-blocks is the familiar tool; drawing would be new ground.

Design candidates, cheapest first:

- **Reconstruct without drawing.** Given a formula, ask for the root operator
  (dropdown), the left and right subtrees (string inputs, parseable), and the
  depth (integer). Fully determines the tree, every part auto-grades, and it
  randomises — generate a WFF, compute its properties.
- **`pl-order-blocks` with indentation** to encode tree structure. The element
  is already used 33 times here, so the idiom is familiar.
- **Where does it fail?** Give `~(p v q))` — the lecture 2 theorem — and ask
  where the first failure is. Outside-in dies at `q)`; a depth counter dies at
  the final `)` going to −1; recursive descent *parses `~(p v q)` successfully*
  and only rejects on leftover input. Four methods, four different answers, all
  correct. Good examlet material and it needs no new widget.
- A genuine drawn tree. Most work, most fidelity, defer.


- [x] ~~**A WFF generation question.**~~ Written 2026-09-12:
      `2026W1/logic/wff-structure`. Students build WFFs to spec, hit one that
      cannot exist, find that atoms = binary + 1, check that every grammar rule
      preserves it (structural induction, named after the fact), and finally
      construct a 13-character impostor with a WFF's exact symbol counts that
      the grammar still rejects. Graded by a hand-written recursive-descent
      parser. **Still wanted:** apply a named rule to a given line; give the
      rule sequence producing a target formula; spot the illegal step.

- [ ] **Write more WFF questions.** WFFs are ~46% of lecture 2 but only 2 of 294
      questions in the bank (`2026W1/logic/WFF1`, `WFF2`), and both test
      recognition — "is this a WFF?" / "which of these are WFFs?" Nothing asks
      for a **generation** -- building a formula by applying the rules -- which
      is the part class spends longest on and the
      same machinery as the context-free grammars in week 10. Decision
      2026-09-10: fix the imbalance by adding questions, not by cutting class
      time. Candidates: apply a named rule to a given line; give the rule
      sequence that produces a target formula; spot the illegal step in a
      generation. (Avoid the word "derivation" in student-facing material: in
      formal language theory it is correct, but in a logic course it collides
      with deriving a conclusion from premises, which arrives with Rules of
      Inference.)
      Note the 46%-vs-2-questions figure understates WFFs' weight: **logical
      equivalence is a relation between well-formed formulas**, so the 76
      equivalence questions in the bank presuppose WFFs rather than competing
      with them. "Is $(p \lor q) \equiv (q \lor p)$?" only means something once
      both sides are known to be legal formulas, and the equivalence laws are
      rewrite rules on formula structure. Time spent on WFFs is not time taken
      from equivalence; it is what makes equivalence statable.

## Open decisions

- [ ] Course part titles and week spans — currently Part 1/2/3 starting weeks
      1, 6, 11, all titled "Topic to be decided".
- [x] ~~TA office hours.~~ By appointment, for all three.
- [ ] Final exam window — in the ORCA, same as the examlets. Date still *TBC*.
- [x] ~~In-class activities for lectures 2 and 3.~~ Settled: lecture 2 used
      Activity 1, lecture 3 uses Activity 3 (`class3-equivalence`). Both linked
      from a slide.
- [ ] `slides/_unassigned/14_wed_graphs.qmd` — Graphs has no slot in the 35.
      Also parked: the three `XX_` Representation-as-Encoding decks and
      `misc_skipped.qmd`.
- [ ] Optional: even out packets 11, 12 and 14 (1, 5 and 1 Tricksters). Card
      swaps that keep every fact true are in the lecture-01 lesson plan.

## Weak spots in the term

- **Week 2** carries HW1 nine days after the first class, and is where the async
  Fridays begin.
- **Weeks 6 and 10** have no tutorial, no homework and no examlet. Week 6 has no
  in-person class at all (Thanksgiving, then two videos); week 10 is one Friday
  video.
