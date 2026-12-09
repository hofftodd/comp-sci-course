# Degree consistency audit, round 2 (December 2026)

Year 2 Spring and Year 3 Fall were edited after the November audit (degree-consistency-audit.md), and Years 2 and 4 gained 30 optional history and ethics lessons. This round re-checked those parts. Two auditor agents checked the core lessons of Year 2 Spring and Year 3 Fall against the rest of the degree; a third checked the new optional lessons. Their reports are below unedited, except that item numbers continue from one report to the next, and each is followed by the professor's response.

---

## Degree audit: Year 2 Spring after its last edits

I checked 232 references in the core lessons of CS 220, CS 230, CS 240 and PHYS 250. 106 are references from these four courses to other courses. The other 126 are references into them from Year 3 Spring and Year 4 courses (cs330, cs360, cs365, cs370, cs380, cs410, cs430, cs450, cs470, cs480, cs490, cs491). I also checked recaps and terms these courses share with other courses. Optional lessons were skipped on both sides. I found 8 problems: 4 recaps or term definitions that contradict another course, 3 references that overstate what the cited lesson says, and 1 later-course rule that contradicts the CS 240 rule it says it extends. Four smaller notes follow; they are not counted. No files were edited. The prompt says not to use git, so I didn't read the commit diffs. Instead I checked the current text of every core lesson, which includes the edited passages. Course text comes from `node scripts/dump_course.js`, saved in /tmp/audit/<id>.txt.

1. **Term contradiction: SHA-1 called unique**
   - **Where:** cs240, se2 (Lesson 2, Version control in teams), notes, "What Git stores".
   - **Quote:** "Git uses a cryptographic hash, SHA-1, whose 160-bit output is, in practice, unique to its input."
   - **Problem:** CS 380 says SHA-1 is broken for collisions and that two files with the same SHA-1 digest have been published. CS 240's "in practice, unique" contradicts that. CS 380 Lesson 3 even cites this CS 240 lesson ("CS 240 Lesson 2 met SHA-1 naming Git objects") without correcting it.
   - **Evidence:** cs380 sc3 (Lesson 3): "MD5 and SHA-1 are broken for collisions: … in 2017 researchers published two different PDF files with the same SHA-1 digest. Git has been moving from SHA-1 to SHA-256 for this reason." I searched cs240 Lesson 2 for "collision", "2017" and "SHA-256" and found nothing.
   - **Fix target:** data/cs240.js. For example: "whose 160-bit output makes accidental clashes between different contents practically impossible (deliberate SHA-1 collisions have been made since 2017, CS 380 Lesson 3, and Git is moving to SHA-256)".

2. **Wrong recap: CS 102 Lesson 6 and unittest.mock**
   - **Where:** cs240, se3 (Lesson 3, Testing in depth), section "Test doubles".
   - **Quote:** "CS 102 Lesson 6 wrote fakes by hand. The vocabulary distinguishes several kinds: … Python's standard library has unittest.mock. A Mock object accepts any call, returns whatever you configure, and remembers every call made to it"
   - **Problem:** CS 240 says CS 102 Lesson 6 only wrote fakes by hand, and presents unittest.mock as new. CS 102 Lesson 6 already taught unittest.mock and Mock, with a worked example, and compared when to use a mock and when a hand-written fake.
   - **Evidence:** cs102 c6 (Lesson 6): "Python's unittest.mock module can build such stand-ins automatically. A Mock object accepts any method call, returns another mock, and records every call so you can check it afterwards." This is followed by `from unittest.mock import Mock` / `gateway = Mock()`, and later "When should you use which? A mock is quickest when … A hand-written fake is better when…".
   - **Fix target:** data/cs240.js. For example: "CS 102 Lesson 6 wrote fakes by hand and met unittest.mock's Mock. This lesson names the kinds of test double more precisely: …", and present the Mock example as a reminder.

3. **Term defined differently: "fake"**
   - **Where:** cs240, se3 (Lesson 3), "Test doubles", list of kinds, against cs102 c6 (Lesson 6).
   - **Quote (CS 240):** "a fake is a working but simplified implementation, such as an in-memory dictionary in place of a database; … a mock records how it was called, so the test can check that the code under test called it correctly"
   - **Quote (CS 102 Lesson 6):** "A fake is a simple stand-in object with the same interface that records what it was asked to do, like FakeGateway in Lesson 4's Practice 4". Its key term: "Fake: A simple stand-in for a real dependency, used in tests."
   - **Problem:** CS 102 defines a fake as something that records calls. CS 240 gives that job to a mock and defines a fake as a working simplified implementation. So CS 102's FakeGateway is a mock by CS 240's definition, and the difference isn't mentioned.
   - **Evidence:** Both quotes above. I searched cs240 for "FakeGateway" and for any remark that CS 102 used "fake" more loosely, and found nothing.
   - **Fix target:** data/cs240.js. Add one sentence, for example: "(CS 102 used 'fake' for any hand-written stand-in; in this vocabulary, its FakeGateway, which records calls, is a mock.)"

4. **Contradicting rule: caret ranges for 0.0.x versions**
   - **Where:** cs491, cx5 (Lesson 5, Maintaining the system), CODE semver_resolve, against cs240 se6 (Lesson 6), CODE semver.
   - **Quote (CS 240):** "satisfies(version, requirement) for requirements in the caret form "^2.3.1", which accepts any version at least 2.3.1 with the same major number (for a major number of 0, the minor number must match instead…)"
   - **Quote (CS 491):** "Extend CS 240's satisfies to the constraint language in the notes. … ^V (npm's caret: … ^0.2.3 is below 0.3.0 and ^0.0.3 below 0.0.4; if all three parts are 0, the patch counts, so ^0.0.0 is below 0.0.1 and allows only 0.0.0)"
   - **Problem:** The two rules disagree when the major and minor numbers are both 0. Under CS 240's rule, ^0.0.3 accepts 0.0.5, because the minor number 0 matches. Under CS 491's rule it doesn't. CS 491 says it extends CS 240's function, but it actually changes the existing behavior, and it doesn't say so.
   - **Evidence:** Both quotes. CS 491's table also gives "^0.4.2 is below 0.5.0", which agrees with CS 240. The only conflict is the 0.0.x case.
   - **Fix target:** data/cs491.js. Add a note, for example "(CS 240's simpler rule let ^0.0.3 accept 0.0.5; npm's caret, used here, doesn't)". Alternatively, change CS 240's prompt to npm's full rule.

5. **Contradicts CS 310: virtual machines "nothing to do with" virtual memory**
   - **Where:** cs240, se7 (Lesson 7, Continuous integration, code review and static analysis), first section.
   - **Quote:** "it starts a fresh virtual machine (a complete simulated computer, … run as a program on a real server; it has nothing to do with CS 230's virtual memory except the idea of a convincing imitation)"
   - **Problem:** CS 310 teaches that virtual machines are built on the page-table machinery of virtual memory. Hardware support for virtual machines walks two levels of page tables, and older hypervisors kept shadow page tables. "Nothing to do with" is too strong, and contradicts what students learn next year.
   - **Evidence:** cs310 os8 (Lesson 8), "Virtual machines": "…later nested page tables (Intel's EPT, AMD's NPT), with which the hardware walks two levels of translation, guest virtual to guest physical to host physical, instead of the hypervisor maintaining "shadow" page tables in software." The same lesson's summary lists "nested page tables" among the course's shared ideas.
   - **Fix target:** data/cs240.js. For example: "(not the same thing as CS 230's virtual memory, though virtual machines rely on it, as CS 310 Lesson 8 shows)".

6. **Recap overstates CS 210: overflow detection from the signs**
   - **Where:** cs230, ar2 (Lesson 2, Combinational circuits: choosing and adding), section on subtraction and overflow.
   - **Quote:** "CS 210 detected overflow from the signs: two operands of the same sign giving a result of the other sign."
   - **Problem:** CS 210 never states this rule. It only asks students to work it out in a practice problem, whose solution isn't shown. A student who skipped P2 meets the rule here as if it had been taught.
   - **Evidence:** cs210 sy1 (Lesson 1), the only place the sign rule comes up: "P2. With 8-bit two's complement, compute 100 + 50 and −100 + (−50). What does the hardware produce in each case, and how could it detect that overflow happened from the signs alone?" The lesson's "Overflow" section and key term give only wrap-around modulo 2ʷ. I searched cs210 for "same sign", "other sign" and "signs" and found only P2.
   - **Fix target:** data/cs230.js. For example: "CS 210 Lesson 1's Practice 2 asked how to detect overflow from the signs. The answer: two operands of the same sign give a result of the other sign."

7. **Reference overstates: "how Turing proved it"**
   - **Where:** cs240, se7 (Lesson 7), section on the limits of static analysis.
   - **Quote:** "the halting problem (no program can decide, for every program and input, whether that program eventually stops; MATH 120's optional history lesson tells how Turing proved it)"
   - **Problem:** MATH 120's optional lesson states the result in one sentence but doesn't say how Turing proved it. The proof is in CS 320 Lesson 8.
   - **Evidence:** math120 optional lesson "From Boole to Shannon: how logic became hardware": "Alan Turing defined an abstract machine that reads and writes symbols on a tape, and proved that no such machine can decide in general whether another machine halts." That is the lesson's only mention of the halting problem, apart from a key term. cs320 tc8 (Lesson 8) gives the proof and Rice's theorem.
   - **Fix target:** data/cs240.js. Change to "MATH 120's optional history lesson tells the story, and CS 320 Lesson 8 gives the proof".

8. **Reference overstates: CS 240 "sent HTTP requests to a server"**
   - **Where:** cs330, nw1 (Lesson 1, How networks work), first paragraph.
   - **Quote:** "CS 240 Lesson 6 sent HTTP requests to a server"
   - **Problem:** CS 240 Lesson 6 never sends a request over a network. It shows the text of one request and its response, and simulates a server with an ordinary function, `handle(method, path, …)`. (CS 330's later recap, "CS 240 Lesson 6 showed HTTP's messages…", is accurate.)
   - **Evidence:** cs240 se6: "A client sends a request: a method, a path, some headers … The server sends back a response…", the POST /orders example, and `print(handle("GET", "/books/99"))  # (404, {'error': 'no such book'})`. I searched cs240 for "urllib", "requests." and "http.client" and found nothing.
   - **Fix target:** data/cs330.js. Change to "CS 240 Lesson 6 showed the HTTP requests a client sends and the responses a server returns".

**Notes (minor, not counted)**
- **CS 220 relies on an elective without saying so.** cs220 al5 (Lesson 5) says "it is unrelated to the relaxation method for potentials in PHYS 250, which repeatedly averages grid values". The README lists PHYS 250 as an elective. CS 230 and CS 240 flag electives ("the PHYS 250 elective", "the WRIT 100 elective"); CS 220 doesn't. The sentence explains enough to stand alone, so this is only a wording mismatch.
- **Different iteration counts for password hashing.** cs240 se8 (Lesson 8) uses `pbkdf2_hmac("sha256", …, 100_000)` and says 100,000 iterations make each guess costly. cs380 sc3 (Lesson 3) says "PBKDF2-HMAC-SHA256 with 600,000 iterations is a current recommendation" and cites the CS 240 code without remarking on the difference. One clause in CS 380 would reconcile them.
- **Ambiguous lockfile citation.** cs491 cx5 (Lesson 5) says "CS 240 and CS 380 Lesson 8 explained lockfiles". CS 380 Lesson 8 does, but CS 240's lockfile material is in Lesson 7 ("Projects therefore **pin** exact versions in a lock file…"). The sentence reads as if both are Lesson 8.
- **Unverifiable claim about CS 240's project.** cs490 pj1 (Lesson 1) says "CS 240's team project gave you a specification and an instructor-assigned team for one term". CS 240 says only "A term-long team project lets you try each one". Nothing there says how teams are formed or that a specification is given.

All 224 other references were confirmed against the cited lessons. These include every CS 220 citation of CS 101, CS 102, CS 201, MATH 120, MATH 121 and MATH 131; every CS 230 citation of CS 210, MATH 120 and MATH 220; every PHYS 250 citation of PHYS 150, MATH 130, MATH 131, MATH 220, CS 220 and CS 230 (including the November fixes to "MATH 130 Lesson 5" and "PHYS 150 Lesson 4"); and the November fixes in CS 240 (Therac-25, "CS 201 Lesson 3: since Python 3.3"). I also checked shared numbers and conventions and found no conflicts: 4 KB pages and the 2²⁰-page flat-table example agree with CS 310 Lesson 6; the permission bits agree with CS 380 Lesson 5; the dynamic power CV²f is stated consistently in PHYS 250 and CS 230; full-jitter backoff agrees with CS 410 Lesson 8; Amdahl's law agrees with CS 310 and CS 491; and signal speeds agree with CS 330 and CS 410 (2 × 10⁸ m/s, c/1.47). I re-ran PHYS 250 Lesson 4's integrator comparison by hand (2.682 against 1.0) and checked the 159 kHz in Lesson 5; both are correct.

---

## Degree audit: Year 3 Fall after its last edits

I checked about 180 items across the four courses' core lessons and found 5 problems: 1 wrong reference, 1 notation clash between courses, 1 overclaimed reference, 1 term defined differently in two courses, and 1 wording that misattributes a function to an earlier course.
- **Outgoing:** 102 references from CS 310, CS 320, CS 340 and CS 350 to other courses.
- **Incoming:** 71 references from the core lessons of Year 3 Spring and Year 4 into these four courses.
- **Forward references:** 8 from earlier courses ("Operating Systems explains how", "CS 340 covers", and so on).
- **Recaps:** I also checked recaps and shared terms against the original courses: page tables and TLB, the process, deadlock handling, B-trees, P/NP and reductions, Amdahl's law, matrices and the cross product, sRGB, and the storage latency numbers.

The Year 3 Fall courses have no optional lessons. The 4 references from Year 4's new optional lessons were left out of scope. I edited no repository files; the dumps are in /tmp/audit3/. The task prompt says both "do not use git" and "see `git log -p`", so I used only read-only `git log` and `git show` to find the edited passages. No commit after a957b6b touches data/cs310.js, cs320.js, cs340.js or cs350.js.

9. **Wrong reference: independent events**
   - **Where:** cs340, db6 (Lesson 6, Query processing and optimization), notes, the list of selectivity estimates.
   - **Quote:** "p AND q: sel(p) · sel(q), assuming the conditions are independent (MATH 230's independent events)"
   - **Problem:** MATH 230 never defines independent events. It uses independence (naive Bayes, binomial and Poisson assumptions) but takes the definition as known. The definition is in MATH 121 Lesson 6.
   - **Evidence:** math121 d6 (Lesson 6, Discrete probability): "Events A and B are independent if P(A and B) = P(A) · P(B), equivalently P(A | B) = P(A)", with the key term "Independent events: Events with P(A and B) = P(A)·P(B)." Searching math230.txt for "independen" finds only uses, such as "assumes features are independent given the class" and "n independent Bernoulli(p) trials", and no definition.
   - **Fix target:** data/cs340.js. Change to "(MATH 121 Lesson 6's independent events)".

10. **Notation clash: s in Amdahl's law**
    - **Where:** cs310, os3 (Lesson 3, Threads and concurrency), notes, the paragraph starting "Critical sections should be short".
    - **Quote:** "as in Amdahl's law (CS 230 Lesson 8), the serial part limits speedup. If a fraction s of all the work is done holding one lock, that work takes at least s of the one-thread running time … so the program can never be more than 1/s times faster."
    - **Problem:** CS 230 Lesson 8, the lesson cited, uses s for the number of cores (the speedup factor) and p for the parallel fraction. CS 310 reuses s for the serial fraction. A student who checks the cited formula and puts CS 310's s into it gets the wrong quantity.
    - **Evidence:** cs230 ar8: "If a fraction p of a program's work can be split among s cores and the rest must run serially, then the speedup is speedup = 1 / ((1 − p) + p/s)". Its key term: "Amdahl's law: Speedup = 1/((1 − p) + p/s) when a fraction p of the work is sped up by a factor s."
    - **Fix target:** data/cs310.js. Write the bound in CS 230's notation: "If a fraction 1 − p of all the work is done holding one lock … never more than 1/(1 − p) times faster, the limit of CS 230's formula as s → ∞." Alternatively, use a letter CS 230 doesn't use.

11. **Overclaimed reference: the file system calls**
    - **Where:** cs310, os7 (Lesson 7, File systems), notes, first section.
    - **Quote:** "The system calls are the ones CS 210 Lesson 8 introduced: open(path, flags) returns a file descriptor, read(fd, buf, n) and write(fd, buf, n) transfer bytes at the current offset and advance it, lseek moves the offset, and close releases the descriptor."
    - **Problem:** CS 210 Lesson 8 never mentions lseek. It names close only in a practice problem that models a descriptor table, not as a system call. The November audit accepted the missing signatures for open, read and write, but it didn't cover lseek or close.
    - **Evidence:** cs210 sy8: "fork, execve, read, write and open are system calls". Searching cs210.txt for "lseek" finds nothing. "close" appears only in CODE fd_table: "close(fd) frees it; closing a descriptor that isn't open raises OSError."
    - **Fix target:** data/cs310.js. Write "open, read and write are the system calls CS 210 Lesson 8 introduced; lseek and close complete the set: …", or otherwise mark lseek and close as new.

12. **Term defined differently: data race**
    - **Where:** cs310, os3 (Lesson 3), notes and key term; and cs230, ar8 (Lesson 8, Parallelism and performance), notes.
    - **Quote (CS 310):** "Data race: Two threads accessing the same memory at the same time, at least one writing, with nothing ordering the accesses."
    - **Quote (CS 230):** "avoiding data races, where two threads update the same memory at once"
    - **Problem:** CS 230's informal definition says both threads update. CS 310's definition, the standard one, also counts one write racing with a read. CS 230 points ahead to this course ("a central topic of Operating Systems in Year 3"), and CS 310 doesn't say that it widens the earlier definition. CS 360 Lesson 8 uses CS 310's sense ("Rust rules out data races (CS 310 Lesson 3)").
    - **Evidence:** the two quotes above (cs230.txt line 1009; cs310.txt key terms, line 636).
    - **Fix target:** data/cs230.js (Year 2 Spring, another auditor's scope). Change to "where two threads access the same memory at once and at least one writes". Or, in data/cs310.js, add a note that the definition includes read–write races.

13. **Misleading attribution: executemany**
    - **Where:** cs340, db2 (Lesson 2, SQL I: tables, queries and joins), notes, after the setup code.
    - **Quote:** "executemany runs the statement once per tuple, filling each ? from it, exactly as in CS 240 Lesson 8"
    - **Problem:** As written, the sentence says CS 240 Lesson 8 showed executemany. It didn't: it showed one `cursor.execute` call with a ? placeholder. Only the placeholder is "as in CS 240 Lesson 8".
    - **Evidence:** cs240 se8: `cursor.execute("SELECT * FROM users WHERE name = ?", (name,))`. Searching all dumps for "executemany" finds it only in cs340 and cs491.
    - **Fix target:** data/cs340.js. Write "executemany runs the statement once per tuple, filling each ? from it (the placeholder of CS 240 Lesson 8)".

The edited passages contradict no other course:
- **CS 310:** Peterson's proof, which CS 450 Lesson 4 still matches, and the bitmap arithmetic.
- **CS 320:** the Kleene's theorem pointer, the backreference argument and the distinguishing-set fixes.
- **CS 340:** the "three kinds of page" note, whose new "CS 210 Lesson 7" citation is correct; the FROM-subquery example; and the CLR example.

I recomputed CS 430's claim that, on 1 2 3 4 1 2 5 1 2 3 4 5 with 3 frames, LRU makes 10 faults and OPT 7. I also recomputed CS 350's Blinn–Phong angles (22.2°/41.4° and 7.11°/14.11°) and the sRGB value that CS 490 cites ("128 → about 22%", 0.2159). All are correct.

---

## Professor's response (items 1 to 13 and the notes)

Each claim was checked against the current course text (`node scripts/dump_course.js`) before editing.

1. **SHA-1 called unique.** Confirmed. cs240 se2 now says SHA-1's 160 bits make it practically impossible for two different contents to get the same name by accident, and adds that deliberate collisions have been made since 2017 (CS 380 Lesson 3) and that Git is moving to SHA-256.
2. **CS 102 Lesson 6 and unittest.mock.** Confirmed. cs240 se3 now says CS 102 Lesson 6 wrote stand-ins by hand and met `unittest.mock`, and introduces the Mock example with "As CS 102 showed, Python's `unittest.mock` builds mocks for you."
3. **"Fake" defined differently.** Confirmed. Added after the list of kinds in cs240 se3: CS 102 used "fake" for any hand-written stand-in; in this vocabulary its `FakeGateway`, which records what it was asked to do, is a mock.
4. **Caret ranges for 0.0.x.** Confirmed. CS 240's rule is kept (it is a simpler exercise); cs491-code.js's `semver_resolve` prompt now says npm's rule "tightens CS 240's simpler rule, under which ^0.0.3 accepted 0.0.5". Behaviour, tests and solution are unchanged; the problem checks pass.
5. **Virtual machines and virtual memory.** Confirmed against cs310 os8. cs240 se7 now says a virtual machine is "not the same thing as CS 230's virtual memory, though virtual machines rely on it, as CS 310 Lesson 8 shows".
6. **Overflow from the signs.** Confirmed: CS 210 asks it only in Lesson 1's Practice 2. cs230 ar2 now says so and gives the answer.
7. **"How Turing proved it".** Confirmed. cs240 se7 now says MATH 120's optional history lesson tells the story and CS 320 Lesson 8 gives the proof.
8. **"Sent HTTP requests to a server".** Confirmed. cs330 nw1 now says CS 240 Lesson 6 showed the HTTP requests a client sends and the responses a server returns.
9. **Independent events.** Confirmed. cs340 db6 now cites MATH 121 Lesson 6.
10. **s in Amdahl's law.** Confirmed. cs310 os3 now writes the bound in CS 230's notation: a fraction 1 − p done holding the lock, so never more than 1/(1 − p) times faster, the limit of CS 230's formula as the number of cores s grows without bound. The practice answer uses only numbers (0.2, 5) and needed no change.
11. **lseek and close.** Confirmed. cs310 os7 now says open, read and write are system calls CS 210 Lesson 8 introduced, and that two new ones (lseek and close) complete the set.
12. **Data race.** Confirmed. cs230 ar8 now defines data races as "two threads access the same memory at once and at least one writes", matching CS 310's key term.
13. **executemany.** Confirmed. cs340 db2 now says "filling each ? from it (the placeholder of CS 240 Lesson 8)".

**Notes**

- **CS 220 and the PHYS 250 elective.** Changed cs220 al5 to "the relaxation method for potentials in the PHYS 250 elective".
- **PBKDF2 iteration counts.** Added to cs380 sc3: "CS 240 Lesson 8's 100,000 shows the idea but is below it".
- **Lockfile citation.** cs491 cx5 now reads "CS 240 Lesson 7 and CS 380 Lesson 8 explained lockfiles".
- **CS 240's project.** Partly wrong: CS 240's rubric (its policies, shown on the course page but not in the dump) says "Teams: assigned by the instructor", so that part is supported. Nothing says CS 240 gives a specification; its rubric says teams "build and maintain a web service". cs490 pj1 now says CS 240's project "gave you the product to build, a web service, and an instructor-assigned team for one term".

Checks: `node --check` on every edited file, `validate_content.js` (all good), the problem checks (407 problems, 0 found), `test_dump_course.js` (all passed) and `lesson_time.js --long` (0 lessons over 100 minutes).

---

## Degree audit: the new optional lessons

I audited the 30 new optional lessons, two at the end of each of cs201, cs210, math220, math230, cs220, cs230, cs240, phys250, cs410, cs490, cs430, cs470, cs491, cs480 and cs450. I dumped all 33 courses to /tmp/auditopt/ and checked each lesson against the six criteria in the brief. For criterion 1, I opened the cited place for every lesson, sidebar and optional-lesson reference (about 170 of them) and compared it with the claim. For criterion 2, I searched every dump for each person, event, law and number a lesson names. For criteria 3 and 4, I checked whether earlier courses already tell the same story or introduce the term. For criterion 5, I checked each quiz against the lesson text. For criterion 6, I compared the lessons the brief named as likely overlaps: data-center energy in PHYS 250, CS 230 and CS 470, and the Software Engineering Code in CS 240 and CS 480. I re-ran the lessons' numbers and code:
- the cable simulation (41.6 / 159.0 / 621.1);
- the barrier-method table;
- Braess's coordinated optimum (500 / 1,750 / 1,750 drivers, 64.7 minutes average, ratio 1.24);
- the condition number of [[0.0001, 1], [1, 1]] (2.62);
- the interval-analysis output;
- the arithmetic behind the quizzes (tea test 17/70, base rates 47% and 36%, 438 GWh, PUE, law of squares, gcd(89, 55)).

All of them match. The Software Engineering Code is consistent between CS 240 and CS 480. I found 8 problems. Most are small: 2 wrong or inaccurate references, 3 contradictions or tensions with other lessons, 2 duplications between new lessons, and 1 tool that is never taught. No repository files were edited.

14. **Wrong reference (Ørsted)**
    - **Where:** phys250, optional lesson telegraph, section 1 "Wires that carry messages".
    - **Quote:** "Once Ørsted had shown that a current deflects a compass needle (Lesson 5)"
    - **Problem:** The compass experiment is told in Lesson 4 (Magnetism), not Lesson 5. Lesson 5 only says that Ørsted showed currents make magnetic fields, and never mentions a compass.
    - **Evidence:** phys250 Lesson 4 (em4) opens: "In 1820 Hans Christian Ørsted noticed that a current in a wire deflected a nearby compass needle: magnetism and electricity are connected." Lesson 5 (em5) has only "Ørsted showed that currents make magnetic fields. Michael Faraday spent years looking for the reverse…".
    - **Fix target:** data/phys250.js. Change "(Lesson 5)" to "(Lesson 4)".

15. **Wrong recap (S3 "cells")**
    - **Where:** cs410, optional lesson cloudrisk, the paragraph after "Three recent failures".
    - **Quote:** "Another is the "cells" of the S3 sidebar: divide a service into independent copies so that one failure has a limited blast radius."
    - **Problem:** The S3 sidebar describes cells as smaller partitions of a subsystem, not as copies. In this course "copies" means replicas (Lesson 3), which is a different idea from partitioning (Lesson 6).
    - **Evidence:** cs410 Lesson 8, "[SIDEBAR practice: The S3 outage of 2017]": "work was prioritized to break the index subsystem into smaller partitions, which Amazon calls cells, so that a failure affects less and a restart is faster."
    - **Fix target:** data/cs410.js. Change to "divide a service into independent partitions (cells) so that one failure has a limited blast radius."

16. **Duplication between new lessons (data-center electricity figures)**
    - **Where:** cs470, optional lesson dlpeople, section 3 "Compute, energy and who can take part".
    - **Quote:** "The International Energy Agency (IEA) estimated that data centres used about 415 TWh of electricity in 2024, about 1.5% of the world's total, and projected about 945 TWh by 2030, with AI the largest driver."
    - **Problem:** The same IEA figures are already given, with the same wording, in PHYS 250's optional lesson (Year 2), and the 1.5% figure is also in CS 100 Lesson 5. CS 470 presents them as new and doesn't point back. PHYS 250's version also has newer information (2025 growth of 17%, LBNL's US figures), so a student who took both sees the same numbers twice with no link between them.
    - **Evidence:** phys250 optional lesson gridethics: "The International Energy Agency (IEA) estimated in April 2025 that data centers used about 415 terawatt-hours (TWh) in 2024, about 1.5% of the world's electricity, and projected about 945 TWh by 2030, with AI the main driver." cs100 Lesson 5: "The International Energy Agency estimated that data centers used about 1.5% of the world's electricity in 2024". gridethics does point to CS 230's lesson, but neither CS 230 nor CS 470 points to gridethics.
    - **Fix target:** data/cs470.js. Add "(PHYS 250's optional lesson on data centers and the grid gave these figures and what the demand does to power grids)", or cut the sentence down to a pointer plus the Epoch AI material, which is new.

17. **Possible contradiction between new lessons (how much of the footprint comes from electricity)**
    - **Where:** cs470, optional lesson dlpeople, section 3, compared with cs230, optional lesson hwethics, "Embodied and operational costs".
    - **Quote (CS 470):** "Electricity is a small part of the money but not of the environmental footprint"
    - **Quote (CS 230):** "'Chasing Carbon', argued that this success has shifted the balance: for phones and for data-center equipment alike, most of the carbon footprint now comes from manufacturing and infrastructure, not from use."
    - **Problem:** A student who took CS 230 learned that for data-center equipment, most of the footprint now comes from manufacturing rather than electricity. CS 470 implies the opposite and doesn't mention embodied carbon. The two claims can be reconciled (it depends on how clean the grid is and how heavily the hardware is used, as CS 230's own "Replace or keep?" bullet says), but neither lesson does it.
    - **Evidence:** CS 230 Q1: "where does most of a phone's carbon footprint now come from? … ans: Manufacturing and infrastructure". CS 470 Lesson 6 computes a training run's footprint from electricity alone ("605 MWh and about 242 tonnes of CO₂").
    - **Fix target:** data/cs470.js. Qualify the sentence, for example "Electricity is a small part of the money but can be a large part of the footprint, depending on the grid; the hardware's manufacture adds embodied carbon too (CS 230's optional lesson on the physical cost of hardware)."

18. **Contradiction with a core lesson (when to ask about ethics review)**
    - **Where:** cs490, optional lesson codesign, section "Is your usability test "research"?"
    - **Quote:** "Rules differ between universities and countries, so ask your instructor before you start, not after."
    - **Problem:** CS 490 Lesson 7 gives a different time: before publishing. The optional lesson's advice is the correct one, since ethics approval has to come before data collection, and CS 491 Lesson 2 also says approval comes before the pilot. So the core lesson is the weaker of the two, and the optional lesson contradicts it without saying so.
    - **Evidence:** cs490 Lesson 7 (pj7): "Usability testing to improve your own product is usually not research, but check with the instructor before you publish results." cs491 Lesson 2: "research ethics approval (CS 490 Lesson 7) before the pilot study, with the consent form, data plan and retention period approved in advance."
    - **Fix target:** data/cs490.js, Lesson 7. Change to "check with the instructor before you collect any data you might publish", so that the core lesson and the optional lesson agree.

19. **A tool the student hasn't met (two-variable Newton's method)**
    - **Where:** cs430, optional lesson lphist, section 3, the barrier-method example.
    - **Quote:** "each time with Newton's method (MATH 130 used it in one variable; here it runs in two) started from the previous answer"
    - **Problem:** No course in the degree teaches Newton's method in more than one variable: no Hessian, and no step that solves a linear system. MATH 130 Lesson 9 covers only the one-variable root-finding version. A student can't see how the table was produced, or reproduce it. (I checked the table by running two-variable Newton, and it is correct.)
    - **Evidence:** Searched every dump for "Hessian" and for multivariable Newton and found nothing. The only Newton's method section is MATH 130 Lesson 9, "Newton's method on the curve y = x squared minus 2".
    - **Fix target:** data/cs430.js. Add one sentence: "in two variables, each step solves a 2 × 2 linear system built from the second partial derivatives (MATH 220 Lesson 2's elimination)", or say only that a standard minimizer was used for each μ.

20. **Contradiction with a core sidebar (MATLAB)**
    - **Where:** math220, optional lesson lahist, section 3.
    - **Quote:** "He wrote a simple interactive matrix calculator to call them and named it MATLAB… In 1984 Jack Little rewrote and extended it for the new IBM PC"
    - **Problem:** MATH 130's sidebar dates MATLAB to 1984 and credits that version with making matrix computation interactive. MATH 220 says the original, earlier MATLAB was already interactive, and that 1984 was a rewrite. The lesson never dates Moler's first version, so the student has no way to reconcile the two. (From general knowledge rather than the course text, Moler's first version dates to the late 1970s.)
    - **Evidence:** math130 Lesson 8 (u5), "[SIDEBAR lang: Languages built for numbers]": "MATLAB (1984) made matrix computation interactive."
    - **Fix target:** data/math130.js. Change to "MATLAB (late 1970s; sold commercially from 1984) made matrix computation interactive". Alternatively, add the first version's date to lahist and note the commercial release.

21. **Duplication between new lessons ("externality")**
    - **Where:** cs430, optional lesson objectives, introduction.
    - **Quote:** "Economists call a cost that falls on someone outside a decision an externality."
    - **Problem:** CS 210's optional lesson memsafety (Year 2) already introduced the term, with its own key-term entry and the same pollution-style explanation. CS 430 presents it as new, and also adds its own key-term entry. This is minor, but it is an unacknowledged repeat between two new lessons.
    - **Evidence:** cs210 optional lesson memsafety: "Economists call a cost that falls on people outside a decision an externality. Pollution is the classic example…", and its key term "Externality: A cost (or benefit) of a decision that falls on people who did not make it."
    - **Fix target:** data/cs430.js. Change to "…an externality (CS 210's optional lesson on memory-unsafe code used the idea)."

## Professor's response (items 14 to 21)

Items 14 to 19 and 21 were fixed by the professors revising Year 2 Spring and Year 4 Fall in the same round; item 20 was fixed directly.

14. PHYS 250 telegraph: "(Lesson 5)" is now "(Lesson 4)", where Ørsted's compass experiment is told.
15. CS 410 cloudrisk: cells are now "independent partitions (cells), each serving part of the data or the customers", not copies.
16. CS 470 dlpeople: the IEA figures now point back to PHYS 250's optional lesson on data centers and the grid, and the 1.5% to CS 100 Lesson 5.
17. CS 470 dlpeople: electricity "can be a large part of the environmental footprint, depending on how clean the grid is", and the paragraph adds embodied carbon from manufacturing, with a pointer to CS 230's optional lesson on the physical cost of hardware.
18. CS 490 Lesson 7 now says "check with the instructor before you collect any data you might publish", which agrees with the codesign lesson and CS 491 Lesson 2.
19. CS 430 lphist: each Newton step is now explained as solving a 2 × 2 linear system built from the second partial derivatives, by MATH 220 Lesson 2's elimination. The μ table was re-run and matches.
20. MATH 130's sidebar now reads "MATLAB (written by Cleve Moler in the late 1970s and sold commercially from 1984) made matrix computation interactive", and MATH 220 lahist now dates Moler's first version to the late 1970s.
21. CS 430 objectives: the externality sentence now credits CS 210's optional lesson on memory-unsafe code.
