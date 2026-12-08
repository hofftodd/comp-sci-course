# Student review: Year 4 Spring

*Round 7, the first to include the optional history and ethics lessons. Part A (CS 491, CS 450) and part B (CS 480) were read by two student agents, each started with no context, using the prompt in `CLAUDE.md`. Saved unedited. Because the term was split, the part A student wasn't told that CS 480 is taken in the same term; items 7, 8, 13, 14 and 15 follow from that. Part B's items were renumbered 16 to 25 to continue part A's numbering.*

## Part A: CS 491, CS 450

I'm a fourth-year student. Before this term I completed CS 100, WRIT 100, CS 101, CS 102, MATH 120, MATH 121, MATH 130, MATH 131, PHYS 150, CS 201, CS 210, MATH 220, MATH 230, CS 220, CS 230, CS 240, PHYS 250, CS 310, CS 320, CS 340, CS 350, CS 330, CS 360, CS 365, CS 370, CS 380, CS 410, CS 490, CS 430 and CS 470. I have not taken CS 480. This term I read CS 491 Capstone Project II and CS 450 Formal Methods and Verification in order. I tried every quiz and practice problem, and I worked through most of the stated numbers by hand.

### CS 491 Capstone Project II

#### cx1: Replanning for the second term

1. "Apply this test to every non-must even when the musts alone fall short of confidence; for a confidence above 0.5 that defers them all, since adding work can't raise the probability back up." I don't think adding work never raises the probability. If the musts' mean is already above capacity, the probability is below 0.5. Adding a story with a large spread increases the sd, and that pushes Φ((capacity − mean)/sd) back toward 0.5, so the probability goes up. I can see that it can't reach a confidence above 0.5. But the sentence says the probability can't go up at all, and I couldn't tell whether that is the claim I'm meant to rely on.

2. P1: "a fifth of the building hours for debt". The notes' code rounds the debt to whole hours (`debt = round(0.2 * build)`), but the problem doesn't say whether to round. I got 40.32 hours of debt, so my feature hours differ from the notes' method by a fraction of an hour. I wasn't sure which answer is expected.

#### cx2: Iterating with users

3. "The verdict needs the observer timings over whole Saturdays that the evaluation report collects (Lesson 6), which Lesson 8 reports". Lesson 6 never describes collecting observer timings over whole Saturdays. It only asks for a status table with measured values. I couldn't find where in Lesson 6 that data collection is covered.

#### cx3: Performance and scaling

No items.

#### cx4: Shipping and operating

4. "a 30-day period with four Saturdays holds 12 × 240 = 2,880 requests, so its budget is about 29 failed requests". A rolling 30-day window is 4 weeks plus 2 days, so some windows contain five Saturdays (15 opening hours, 3,600 requests). The notes chose 30 days over 28 days on purpose. They also say 28-day windows would give "every window ... the same number of Saturdays". So I couldn't tell whether the budget of about 29 requests, and the 20% figure of "about 6 failed check-in requests", hold for every window or only some.

5. P2: "Which paging rule fires first, and when?" With a 10% error rate, the first paging rule (burn above 14.4, meaning errors above 14.4%) can never fire, so only the six-hour rule is left. "Which ... fires first" made me think I had misread the thresholds. I'm also unsure whether the answer should include the ticket rule, which fires much earlier.

#### cx5: Maintaining the system

6. "Advisories usually carry a CVSS score from 0 to 10, from the Common Vulnerability Scoring System maintained by FIRST". FIRST is never explained. I don't know what organization it is.

#### cx6: Evaluating the work

No items.

#### cx7: Documentation and handover

No items.

#### cx8: Launch, final presentation and what comes next

7. "The ACM Code of Ethics (CS 100 Lesson 3), which CS 480 Ethics, Law and Policy of Computing (required, and taken alongside this course) examines in depth". My courses this term are CS 491 and CS 450. I haven't taken CS 480 and it isn't one of my courses this term. I didn't know whether I'm supposed to be taking it now (see item 15).

#### afterlife: After handover: who looks after the software people depend on?

8. "The EU's Cyber Resilience Act (CS 480 Lesson 6) turns this into law". This points to a CS 480 lesson I haven't seen. Everything I know about the Act comes from this paragraph.

### CS 450 Formal Methods and Verification

#### fm1: Specifications, invariants and property-based testing

9. CODE stateful_queue: "The starter has Ring, a fixed-capacity queue stored in a list used as a circle, and it has a bug." and "Then read the shrunk sequence and find the bug". The course text never shows Ring's code, so I can't see what its methods do or find the faulty line. The notes also say "the shrunk sequence of four operations points straight at the faulty line", and I can't check that either. I can write agrees, random_ops and find_failure from the described interface, so this doesn't block the graded part.

#### fm2: SAT solving

No items.

#### fm3: SMT, symbolic execution and bounded model checking

No items.

#### fm4: Model checking concurrent systems

10. In the TLA+ module, `\in` (as in `[i \in {0, 1} |-> "idle"]` and `\E i \in {0, 1}`) and the `---- MODULE Peterson ----` / `====` lines are never explained. The paragraph after the module explains `/\`, `\/`, `~`, `\E`, `\A`, `<<…>>` and `|->`. I guessed that `\in` means ∈ and the dashed lines start and end the module, but nothing says so.

11. P4: "How much can symmetry reduction save at most, and why can't it save that much in general?" The notes describe symmetry reduction in one line: "states that differ only by renaming identical threads are explored once". They never say how many states one class contains. A state in which several threads have the same program counter has fewer distinct renamings. I had to work that out myself, and I'm not sure my count of at most 5! = 120 per class is what's meant.

#### fm5: Hoare logic and program proofs

12. P1: "Does it hold for 32-bit integers too?" Lesson 3 said two different things about 32-bit arithmetic: bit-vectors wrap modulo 2³², and in C "overflow of a signed int is undefined behaviour". The question doesn't say which kind of 32-bit integer it means, and the answer differs: yes with wrapping, possibly not in C.

#### fm6: Proof assistants and verification in practice

No items.

#### industry: Formal methods at work

13. "Since 2011 the aviation standard DO-178C (CS 480 Lesson 5) has had a supplement, DO-333". This points to a CS 480 lesson I haven't taken. I know about DO-178C only from this sentence.

#### promises: What a proof doesn't promise

14. "Should a company that markets a product as 'formally verified' be legally liable ...? Consider CS 480 Lesson 5's discussion of liability." This discussion question depends on CS 480 Lesson 5, which I haven't seen, so I can't use the material it asks me to consider.

### Across courses

15. Both courses point to CS 480 Ethics, Law and Policy of Computing as if I knew it: CS 491 cx8 and afterlife (items 7 and 8), and CS 450 industry and promises (items 13 and 14). cx8 calls it "required, and taken alongside this course". It isn't in my earlier courses or in this term's courses, so every place that leans on it (the Cyber Resilience Act, DO-178C, liability) assumes knowledge I don't have.

## Part B: CS 480

I'm a fourth-year CS student. I've taken the full core sequence, from CS 100/101 through CS 410, CS 430, CS 470 and the CS 490 capstone, plus the math courses (discrete math, calculus, linear algebra, and MATH 230 probability and statistics). My law background is only what CS 100, CS 102's optional lesson, CS 380 and CS 490 touched on. This term's course is CS 480 Ethics, Law and Policy of Computing. I read all eight core lessons and both optional history lessons in order and tried every quiz and practice problem. Most of the numbers checked out when I worked them by hand. The items below are the places where I got stuck or had to guess.

### CS 480 Ethics, Law and Policy of Computing

#### et1: Professional ethics in practice

16. "Framed that way, her reports to the SEC fell under Dodd-Frank, which forbids retaliation against people who report possible securities violations to the SEC". A few paragraphs earlier, the Dodd-Frank bullet describes only the SEC program that pays whistleblowers 10–30% of sanctions. It doesn't mention any anti-retaliation protection. So when the Haugen paragraph says Dodd-Frank is what protected her, it seems to rely on a part of the law that was never introduced.

#### et3: Privacy law and privacy engineering

17. "Generalize these records to make them 2-anonymous on (ZIP, age) with as little generalization as you can" (P1... sorry, P2). The lesson never says how to compare one generalization against another, for example whether trimming one more ZIP digit costs more or less than widening the age bands. The only order I could find is in the kanon programming problem (the i + j level order), so I wasn't sure whether P2 expects that order or some other measure.

#### et4: Algorithmic fairness and anti-discrimination law

18. "Demographic parity | Selection rate | (TP + FP)/n". The table uses n, and it isn't defined. A few lines later the derivation writes the group's size as N ("Write p for a group's base rate … and N for its size"). I guessed that n means the group's size, but the two symbols made me wonder whether they mean different things.

19. "For each rate, give the ratio of the smaller group's value to the larger's" (P1). Both groups have 500 applicants, so I couldn't tell what "the smaller group" refers to. I took it to mean the smaller of the two values, but the wording points to group size.

20. "shortfall(selected, applicants, group, threshold=0.8) … 0 if it already does" (four_fifths). It doesn't say what to return, or whether to raise, when the group has 0 applicants or isn't in applicants at all. impact_ratios leaves such groups out. It also doesn't cover the case where every rate is 0 at n = 0: the hint's loop recomputes the ratios at n = 0, and that would hit impact_ratios' ValueError first.

#### et5: Safety, liability and software failure

21. "in May 2025 a Georgia court let a gross-negligence claim proceed, since contract caps usually don't protect gross negligence". "Negligence" is defined, but "gross negligence" never is. Q6 turns on this idea, and I couldn't explain what makes negligence "gross" or why that difference gets past a contractual cap. I could only repeat the sentence.

22. "tests that achieve modified condition/decision coverage (MC/DC): each condition in each decision shown to independently affect the outcome". The lesson never defines "condition" or "decision", or what it means for a condition to "independently affect" the outcome. I couldn't work out what an MC/DC test set for a simple `if (a && b || c)` would look like.

#### et6: Security law: computer crime, circumvention and disclosure

23. "US public companies must disclose material cybersecurity incidents within four business days of deciding they are material". "Material" is used as a legal test, but the lesson never says what makes an incident material or who decides. So I couldn't tell when the four-day clock starts.

#### et8: AI governance, accessibility law and making policy

24. "Everything else is minimal risk, with no new duties beyond a general duty to support AI literacy" and the table row "Prohibitions; AI literacy | 2 February 2025". The lesson never says what the AI-literacy duty requires or who owes it. That affects P1(d), the spam filter. The table suggests a minimal-risk system has had a duty since 2 February 2025, but the ai_act_tier problem says applies_from returns "None for minimal risk". I couldn't tell whether P1(d) should be answered "no obligations" or "AI literacy, since 2 February 2025".

#### lawhist: Forty years of computing law

(No items.)

#### ethicshist: How computing ethics became a field

(No items.)

### Across courses

25. Several lessons rely on earlier lessons by number for things this course doesn't repeat. Examples: "MATH 230's two-proportion z-test" (et4), "inverse transform" in the Laplace problem (et3), and "CS 370 Lesson 5's confusion" as a function to reuse (et4 hint). I took those courses, but the et4 hint names a specific earlier function, `confusion`, and doesn't say what it returns. If you don't have your CS 370 code at hand, it's unclear what you're supposed to reuse.

## Professor's response

1. CS 491 `commit_scope` prompt: the sentence now says what is true. A story adds to the mean, so it lowers a probability above 0.5. A probability at or below 0.5 can rise as the larger spread pulls it toward 0.5, but it never goes above 0.5, so it never reaches a confidence above 0.5. The rule and the tests are unchanged.
2. CS 491 cx1 P1: the problem now says to round the debt to whole hours, as the notes' code does. The answer now reads 0.2 × 201.6 = 40.32, rounded to 40, so features are 201.6 − 40 − 120 = 41.6, about 42 hours. Checked in Python.
3. CS 491 cx2: Lesson 6 never described this data collection, so I removed the claim. The sentence now says the verdict needs many more check-ins, timed by observers in the same way over whole Saturdays of real use, and that Lesson 8's final presentation reports the result of six such Saturdays (95th percentile 33 seconds). Lesson 8 does say this.
4. CS 491 cx4: the notes now say a 30-day window is four weeks and two days. It holds four Saturdays (2,880 requests, a budget of about 29) or five (3,600 requests, a budget of 36). The figures use the four-Saturday window, the smaller budget. In a five-Saturday window each fraction is four fifths as large: 1.2 budgets becomes 0.96, 8% becomes 6.7% and 60 times becomes 48. The error-budget policy's 20% is "about 6, or 7 in a five-Saturday window". Checked in Python.
5. CS 491 cx4 P2: the question now reads "Which of the two paging rules fires, and when? (Say also whether the other can fire at all, and when the ticket rule fires.)" The answer already covered all three. It also now notes that the 36 failures by 12:31 exceed a five-Saturday budget of 36 too (0.4 × 91 = 36.4).
6. CS 491 cx5: FIRST is now expanded as the Forum of Incident Response and Security Teams, an international association of computer security incident response teams.
7. CS 480 is a required Year 4 Spring course taken alongside CS 491 (the part A student wasn't told this). cx8 now says "a required Year 4 Spring course, taken alongside this one". The sentence doesn't depend on CS 480's content.
8. CS 491 afterlife: the CRA is now described in place as a 2024 regulation that sets cybersecurity duties for makers of hardware and software sold in the EU. The sentence notes that CS 480 Lesson 6, taken alongside this course, covers its reporting rules (it does), and that this paragraph gives what you need here. The paragraph already gives the support-period rule itself.
9. CS 450 `stateful_queue`: the prompt now shows Ring's full code, so the student can see the faulty `__len__` line and check the notes' claim. With capacity 3 the shrunk sequence is push, push, push, len: four operations, as the notes say. Problem checks pass.
10. CS 450 fm4: the paragraph after the module now says that `\in` is ∈, that `{0, 1}` is the set of the two thread ids, and that the dashed `MODULE Peterson` line opens and names the module while the line of `=` signs closes it.
11. CS 450 fm4: the symmetry-reduction bullet now says that with n identical threads a class holds at most n! states, and fewer when threads share a local state (all n in the same state gives a class of one), so the saving is at most a factor of n!. Your count of 5! = 120 per class is what's meant. The P4 answer is unchanged (2,520 classes, 252 × 10, checked).
12. CS 450 fm5 P1: the question now asks about both cases, wrapping arithmetic (Java's `int`, C's `unsigned`) and C's signed `int`. The answer already treated them separately: the swap holds with wrapping and the proof doesn't carry over to C's signed `int`.
13. CS 450 industry: DO-178C is now described in place as the standard certification authorities use to approve the software in civil aircraft. The sentence notes that CS 480 Lesson 5 (taken alongside) covers it; that lesson's table lists DO-178C (2011) and its levels.
14. CS 450 promises: the question now summarizes CS 480 Lesson 5's three relevant bodies of law in a sentence: negligence, strict product liability (which the EU's 2024 Product Liability Directive extends to software) and contractual disclaimers and caps. I checked that Lesson 5 says each of these.
15. Covered by items 7, 8, 13 and 14. I checked every CS 480 reference in CS 491 and CS 450 (four in all, none in the code files). Each points to a lesson that says what's claimed, and each now gives the needed fact in place.
16. CS 480 et1: the Dodd-Frank bullet now also says the Act forbids employers to retaliate against people who report possible securities violations to the SEC, so the Haugen paragraph relies on something already introduced.
17. CS 480 et3: the k-anonymity paragraph now defines the comparison. Each ZIP digit replaced by * is one step, and each widening of the age band along 1, 5, 10, 20, 50, 100 is one step. The least generalization has the fewest steps in total, and ties keep more ZIP digits, the same order as the `kanon` problem. Under that order the P2 answer (4 ZIP digits, 10-year bands, 3 steps) is the unique least one. I checked every pair with 3 steps or fewer.
18. CS 480 et4: the table's formula now reads (TP + FP)/N, where N = TP + FP + FN + TN is the group's size. It is the same N as the derivation.
19. CS 480 et4 P1: now "the ratio of the two groups' values, the smaller value divided by the larger".
20. CS 480 `four_fifths`: the prompt now says that while every rate is 0 no ratio is defined, so `shortfall` goes on to the next count. It raises `ValueError` if the group has no applicants (missing or 0) or can't reach the threshold. The hint says to catch `impact_ratios`' `ValueError` at n = 0. The solution now raises for a missing or empty group (it used to raise `KeyError`). New hidden tests cover the all-zero start and both bad groups. Problem checks pass.
21. CS 480 et5: added a definition of gross negligence. It is a conscious or reckless disregard of an obvious risk, an extreme departure from reasonable care. The lesson also explains why it gets past a cap: courts in many US states, Georgia among them, won't enforce, as a matter of public policy, a clause excusing a party's own gross negligence.
22. CS 480 et5: added definitions of decision, condition and "independently affects", with a worked MC/DC set for `a && b || c`: (T,T,F)→T, (F,T,F)→F, (T,F,F)→F, (T,F,T)→T. The lesson also notes the n + 1 versus 2ⁿ test counts. Outcomes checked in Python.
23. CS 480 et6: "material" is now defined by the Supreme Court's reasonable-investor test. The lesson also says the company decides, without unreasonable delay after discovery, and the four business days run from that decision.
24. CS 480 et8: the minimal-risk bullet now says what the AI-literacy duty (Article 4) requires and who owes it. Providers and deployers must ensure that their staff who operate or use AI systems understand them well enough. It is a duty on the organization in every tier, so the tiers and the programming problem leave it out. P1(d)'s answer now says no obligations attach to the spam filter itself, that the literacy duty falls on the organization, and that this is why `applies_from` returns `None`. (I couldn't check online whether the 2026 Omnibus changed Article 4's wording. The lesson already tells students to check the consolidated text.)
25. CS 480 et4: the z-test reference now names MATH 230 Lesson 7 (which has "The z-test for two proportions") and summarizes the steps in place: pooled rate, difference over standard error, compare with 1.96. The `fairness_metrics` hint now says CS 370 Lesson 5's `confusion(y_true, y_pred)` returned `(tp, fp, fn, tn)` (checked against that problem). The `laplace` prompt now explains inverse transform in a phrase: a uniform random number fed through the inverse of the distribution's CDF.

Checks: `node --check` passes on all six edited data files. `validate_content.js` reports "all good". `check_problems.py` finds 0 problems in 407. `test_dump_course.js` passes. `lesson_time.js --long` reports 0 of 256 core lessons over 100 minutes. The longest edited lesson is fm4 at 81 minutes (slow estimate).
