# Student review: Year 4 Fall

*Round 6, the first to include the optional history and ethics lessons. Part A (CS 410, CS 430) and part B (CS 490, CS 470) were read by two student agents, each started with no context, using the prompt in `CLAUDE.md`. Saved unedited, except that part B's items were renumbered 10 to 17 to continue part A's numbering. Because the term was split, each student was told only its own two courses; items 5, 8, 11 and 17 follow partly from that.*

## Part A: CS 410, CS 430

I'm a fourth-year student. I've finished every course through Year 3: programming, data structures, algorithms (CS 220), systems, operating systems, networks, databases, programming languages, compilers, AI/ML and security, plus discrete maths, calculus, linear algebra and probability/statistics. I read both dumped courses (CS 410 Distributed Systems and CS 430 Advanced Algorithms) in order, optional lessons included, and worked every quiz and practice problem in my head. Most of the arithmetic, traces and derivations I checked came out as stated. These are the places where I got stuck or found something I hadn't been taught.

### CS 410 Distributed Systems

#### di2: Time and order

1. "On receiving a message with timestamp t, the receiver first sets its counter to max(counter, t), then increments it as in rule 1." and "A receipt's timestamp exceeds the message's timestamp by rule 3." The Lamport-clock rules appear as an unnumbered bulleted list, so I had to count bullets to work out which one "rule 1" and "rule 3" meant.

#### di4: Consensus I: Raft

2. "Rule 3 is the election restriction." and later "by rule 3 S2, S3 and S4 all vote for it" and "Rule 3 says L's log was at least as up to date as s's." The three vote conditions are also an unnumbered bulleted list, and the safety argument leans on "rule 3" several times. I had to go back and count bullets to be sure which condition was meant.

3. "Terms never decrease along a log, and s holds e, so Y ≥ T." The lesson asserts this without saying why it holds. Nothing earlier shows that a follower's log can't end up with a later-term entry followed by an earlier-term one, for example after truncations and appends from different leaders. The proof depends on it.

4. "L's last entry was created by the leader of term X, a term after T and before L's, so by the choice of L that leader had e." I couldn't see why X must be strictly before L's own term. That needs L's log, at the time of the vote, to contain no entries from L's own term. That seems true because L hasn't been elected yet, but the proof never says so. Without it, the "by the choice of L" step doesn't apply.

#### di8: Building reliable services

5. `"""Nearest rank (CS 490 Lesson 7): the value at position ceil(p * n / 100), counting from 1."""` I haven't taken CS 490, and nothing says it's a later course. The formula is given right there, so I could follow the code, but the reference points to material I've never seen.

### CS 430 Advanced Algorithms

#### aa4: Linear programming

6. Programming problem simplex_solver: "add slack variables x_n, …, x_(n+m−1), one per row, numbered after the original variables." The notes number the original variables x₁, …, x_n, so a slack called x_n clashes with the last original variable. I had to guess that the problem silently switched to 0-based numbering (originals x₀ … x_(n−1)). This matters because Bland's rule picks the "lowest-numbered" variable.

#### lphist: Linear programming from the diet problem to the patent office (optional)

7. "Minimizing for a shrinking sequence of μ, each time with Newton's method (MATH 130 used it in one variable; here it runs in two) started from the previous answer". MATH 130 only showed Newton's method in one variable, and the lesson doesn't explain what a Newton step is in two variables. I couldn't reproduce or check any row of the μ table. No question depends on it.

### Across courses

8. CS 410 di8 says Φ, the normal CDF, is "a different thing from the suspicion level φ (lowercase) and from the potential Φ of amortized analysis". CS 430 aa1 says CS 201 taught only the aggregate and accounting methods, and that the potential method is new in CS 430. CS 410 di6 calls CS 430 "the Year 4 elective taught this term". So a CS 410 student who isn't taking the elective, or hasn't reached its Lesson 1 yet, gets a reference to a potential Φ they haven't met.

9. CS 410 di6 sends readers to CS 430 for how fixed hash functions relate to the random hash functions that hashing proofs assume ("its Lesson 2" and "its Lesson 5"). The CS 430 lessons match those pointers, so the two courses agree. CS 430 aa5, though, uses hashlib.blake2b (with `digest_size=`, and mentions a `key=` argument), while CS 410 uses SHA-256 for the same job. Neither course says what BLAKE2 is, and I only know SHA-256 from CS 380. I could guess from context that it's another cryptographic hash.

## Part B: CS 490, CS 470

I am a fourth-year CS student. I have taken the full core up to Year 3: programming, discrete math, calculus, linear algebra, probability and statistics, data structures, algorithms, systems, architecture, software engineering (CS 240), OS, theory, databases, graphics, networks, programming languages, compilers, the AI/ML introduction (CS 370) and security (CS 380), plus CS 100 and WRIT 100. This term my courses are CS 490 Capstone Project I and CS 470 Deep Learning. I read both dumps in full, in lesson order, and tried every quiz and practice problem. I also re-ran the numerical examples (PERT, critical path, burndown fits, CD3 totals, feature-flag buckets, contrast ratios, percentiles, SUS, He and Xavier RMS, momentum step counts, dropout, RNN gradients, attention, GPT-2 parameter count, BPE). They all came out as printed, so the items below are about explanation and consistency, not arithmetic.

### CS 490 Capstone Project I

#### pj3: Planning and estimating

10. "Durations are non-negative numbers" and "the list of tasks with zero slack" (CODE critical_path). Durations can be floats, but the problem doesn't say whether "zero slack" means exactly 0. With floats, LS − ES can come out as something like 5.551115123125783e-17. I don't know whether to compare with == 0 or with a tolerance, and the two give different critical paths.

#### pj4: Architecture and design reviews

11. "CS 410 Distributed Systems, a required Year 4 Fall course taken alongside this one (it may not be in your schedule yet)". My Year 4 Fall courses are CS 490 and CS 470, and CS 410 isn't among them. So either I'm missing a required course or this sentence is wrong. "It may not be in your schedule yet" doesn't fit with "required … taken alongside this one", so I can't tell whether I'm expected to know this material.

#### pj5: Working as a team

12. "Repeatedly remove the remaining author who appears in the most files' knower lists (ties by name), until more than half of all files have no remaining knower" (CODE bus_factor). A file can have an empty knower list from the start, for example five authors with 20% each when min_share is 0.25. I can't tell whether such a file already counts as having "no remaining knower" before anyone is removed. If more than half the files are like that, the spec ("until …") suggests returning (0, []). But the hint ("pick …; remove it, then count") always removes at least one author first, which would return 1.

#### pj7: Quality, security and data

13. "pointer targets at least 24 by 24 CSS pixels" and "on a screen 320 CSS pixels wide". "CSS pixel" isn't explained here or anywhere I remember. From graphics I know device pixels, and I don't know whether a CSS pixel is the same thing or a scaled unit.

### CS 470 Deep Learning

#### dl6: Training large models, and deploying them responsibly

14. "Dangerous-capability evaluations test specifically for uplift in areas such as cyberattacks and biological weapons". "Uplift" is used as a technical term but isn't defined. I'm guessing it means how much the model helps someone beyond what they could already do, but the lesson doesn't say.

15. "developers have published model cards, system cards and the results of dangerous-capability evaluations" (sidebar: Staged release). Model cards are traced to CS 370, but "system cards" appear only here, and I don't know how they differ from model cards.

#### nnhist: Winters and springs (optional)

16. The key term says "AI winter: A period of disappointment and reduced funding for AI research, as in the 1970s and the late 1980s." The lesson itself describes "a spring in the 1980s, a cool decade from the mid-1990s" and "The 1990s chill". It never mentions a winter in the late 1980s. Either the key term or the timeline is wrong, or there is a second, late-1980s winter that the lesson leaves out.

### Across courses

17. CS 470 Lesson 6 says "Whether training on copyrighted work is legal is the subject of CS 480 Lesson 2 next term". CS 490 Lesson 4 says CS 410 is a required course this term. Between them, I can't work out which Year 4 courses I'm supposed to be taking when. One says a course I'm not taking runs this term; the other points to a course next term. This is the same confusion as item 11.

## Professor's response

1. CS 410 di2: both lists are numbered on the page (`<ol>`), but the dump prints list items as bullets, so the student had to count. The references now name the rule as well as its number: "as in the first rule (the tick rule)" and "by the third rule (the receive rule)", so they read correctly in either form.
2. CS 410 di4: same cause. The three vote conditions stay numbered, and every reference now says "the up-to-date condition (condition 3)", including the "Condition 3, the up-to-date condition, is the election restriction" sentence, the five-server example and the safety proof.
3. CS 410 di4: added the missing argument in place, as an induction on time: a newly elected leader's entries all come from earlier terms and it appends only entries of its own, larger term; after AppendEntries a follower's log is a stretch of the leader's log (everything from the first conflict on was deleted), possibly followed by the rest of its own old log after a shared entry, which was already in order. So every log stays non-decreasing, and Y ≥ T follows.
4. CS 410 di4: the proof now says it before the cases: at the moment of the vote L is still a candidate, and only a leader creates entries, so L's log has no entry of its own term; hence X is smaller than L's term, which is what the second case uses.
5. CS 410 di8: the `percentile` docstring no longer cites CS 490; it states the nearest-rank rule in full ("the value at position ceil(p * n / 100) of the sorted list, counting from 1"). The code and its output are unchanged. (CS 490 is the required capstone taken alongside CS 410, but nothing here needs it.)
6. CS 430 simplex_solver: the prompt now says the variables are numbered from 0, as Python indexes them: the originals are x₀, …, x_(n−1) (`c[j]` and column j of `A` belong to x_j), and the slacks x_n, …, x_(n+m−1) correspond to the notes' s₁, s₂, …. This is what the solution and tests already did, so Bland's "lowest-numbered" is now unambiguous. Problem checks pass.
7. CS 430 lphist: added a parenthesis after the μ table explaining what Newton's method does here: MATH 130 Lesson 9 finds a zero of a one-variable function; to minimize, it looks for a zero of the derivative, here of both partial derivatives; each step jumps to the minimum of the best quadratic approximation, which means solving a 2 × 2 linear system of second partial derivatives by MATH 220 Lesson 2's elimination, with steps shortened if they would leave the region. It also says the details aren't needed. I re-ran damped two-variable Newton from (1, 1) for μ = 10, 1, 0.1, 0.01, 0.001, and all five rows of the table come out as printed.
8. CS 410 di8: removed "and from the potential Φ of amortized analysis". The sentence now distinguishes only Φ (the normal CDF) from φ (the suspicion level), both of which the lesson uses. The di6 pointer to CS 430 now says "CS 430 Advanced Algorithms, an elective taught this term that you may not be taking", and already said nothing depends on it.
9. CS 430 aa5: the k-minimum-values code's note now says that `hashlib.blake2b` computes BLAKE2b, a cryptographic hash from 2012 used for the same jobs as CS 380's SHA-256 but faster in software and with an adjustable output length, that `digest_size=8` asks for 8 bytes (which `int.from_bytes` turns into a 64-bit number), and that SHA-256 cut to 8 bytes would do as well. The later `key=` mention then refers to a function the student has met.
10. CS 490 critical_path: the prompt now says durations may be floats, that floating-point sums aren't exact (`0.1 + 0.2 == 0.3` is False), and that a slack counts as zero when `abs(slack) < 1e-9`. The solution uses that test, and a new test with durations 0.1, 0.2 and 0.3 (whose slacks come out as 2.8e-17 and 5.6e-17) expects all three tasks to be critical. Problem checks pass.
11. CS 490 pj4: the split caused this. The student was given CS 490 and CS 470 only, but CS 410 is required in Year 4 Fall. Removed "(it may not be in your schedule yet)". The sentence now reads "CS 410 Distributed Systems, the other required course of Year 4 Fall, taken alongside this one, covers them in depth; for this table, the definitions here are enough".
12. CS 490 bus_factor: the spec now says that a file whose knower list is empty from the start already has no remaining knower, so if more than half the files are like that the answer is `(0, [])`. The hint says to count before the first round and after each removal. The solution checks before removing anyone. Two new tests cover this: one where an unknown file counts toward the half (answer `(1, ['A'])`) and one where nobody need be removed (answer `(0, [])`). Existing tests are unchanged and pass.
13. CS 490 pj7: added a paragraph after the WCAG list, and a key term, defining a CSS pixel. It is the unit of web-page layout, 1/96 inch at a typical viewing distance, and the browser draws it with as many device pixels as the screen needs (about 2 or 3 across on most phones). So most phones are 360 to 430 CSS pixels wide, and 320 means a narrow phone or a zoomed-in wider screen.
14. CS 470 dl6: "uplift" is now bold and defined in place: how much the model adds to what a person could already do with existing tools such as search engines and textbooks.
15. CS 470 dl6 sidebar "Staged release": system cards are now explained in place. A system card is a report on a whole deployed product (the model together with its safety training, filters and usage policies) and on the tests run on it, where a model card describes the model.
16. CS 470 nnhist: both are right. CS 100 Lesson 1 also dates the second AI winter to the late 1980s, but it fell on rule-based AI. Section 3 now ends with a paragraph saying so: expert systems were costly to build and maintain, the Lisp-machine market collapsed in 1987, and funding went with them, while neural networks were having their spring. The section 6 summary and the key term ("the 1970s and, for rule-based AI, the late 1980s") now agree with that.
17. Split artifact, as in item 11, plus an unclear "next term". Every reference to CS 480 in this term (CS 410 cloudrisk, CS 430 lphist, CS 470 dlpeople) now names it as "CS 480 Ethics, Law and Policy of Computing, a required course next term" (CS 470 adds "Year 4 Spring"). I checked that each pointer holds: Lesson 2 covers AI training and copyright, and Alice and software patents; Lesson 5 covers liability and CrowdStrike; Lesson 7 covers moderators' lawsuits. Same-term references now say required or elective. CS 410 → CS 430 says "an elective … you may not be taking". CS 430 → CS 410 says "the required course taken alongside this one; it isn't needed here". CS 490 → CS 410 is as in item 11. Each says what's needed in place, or that nothing is.

Checks: `node --check` passes on cs410.js, cs430.js, cs430-code.js, cs470.js, cs490.js and cs490-code.js. `validate_content.js` reports "all good". `check_problems.py` finds 0 problems in 407. `test_dump_course.js` passes. `lesson_time.js --long` reports 0 of 256 core lessons over 100 minutes.
