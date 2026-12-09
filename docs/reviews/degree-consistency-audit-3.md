# Degree consistency audit, round 3 (December 2026)

Year 3 gained 18 optional history and ethics lessons, and all nine Year 3 courses were revised in review round 6 (`y3-fall-student-review-6.md`, `y3-spring-student-review-6.md`). This round re-checked Year 3 after those edits. One auditor agent checked the core lessons of the nine courses against the rest of the degree; a second checked the new optional lessons. Their reports are below unedited, each followed by the response.

---

## Degree audit: Year 3 core lessons after round 6

I dumped all 34 courses with `scripts/dump_course.js` and checked the core lessons of CS 310, 320, 340, 350, 330, 360, 370, 380 and 365. Outbound: every sentence in those lessons that names a course or a "Lesson N" (738 sentences in notes, key terms, sidebars, quizzes and problem prompts, plus 32 in practice answers and quiz explanations read from the data files). About 285 of them cite a numbered lesson of another course; for each I opened the cited lesson and found the passage, and I checked the within-course "Lesson N" pointers against the lesson they name. Inbound: 124 sentences in the seven Year 4 courses that cite a Year 3 course (94 with a lesson number) and 7 in Years 1–2, each checked against the current Year 3 text. Links: all 203 `#c-<course>-<lesson>` links in `data/cs*.js` resolve, and every "Lesson N" link text matches the target's position. I also read every sentence added to the nine courses' core lessons since `c191341` (853 sentences, from a sentence-level diff of the old and new dumps), and searched the core text for reliance on electives, optional lessons, later courses and same-term courses. Every same-term citation carries a gloss ("this term", "taken alongside", "nothing here depends on it"), every mention of CS 350 or CS 365 from a required course is marked optional, and all Year 4 citations of Year 3 lessons still hold after the edits. Five items follow; the first is the only one that sends a student to the wrong place.

1. **CS 370 Lesson 7 cites "MATH 131 Lesson 9" for material that is in MATH 131's optional lesson**
   - **Where:** cs370, ml7 (Lesson 7, "Neural networks and backpropagation"), the paragraph that introduces backpropagation; `data/cs370.js` line 1290. Two citations in one paragraph. Not changed in round 6, but wrong.
   - **Quote:** "If a value feeds *several* nodes, the loss depends on it along several paths, and the chain rule says the contributions add (MATH 131 Lesson 9)" and "(it is the *reverse-mode automatic differentiation* of MATH 131 Lesson 9, described before that by others)".
   - **Problem:** MATH 131 Lesson 9 is k9, "Constrained optimization and double integrals" (Lagrange multipliers, double integrals, Monte Carlo). It has no chain rule and no automatic differentiation. Both ideas are in MATH 131's optional deep-dive lesson `autodiff`, which has no lesson number. So the number is wrong, and a core lesson presents an optional lesson as something the student has had.
   - **Evidence:** MATH 131 optional lesson "Automatic differentiation: how neural networks get their gradients": "The chain rule says how a change in x flows through. Here x reaches f by two paths, and their contributions add:" and the section "### Reverse mode: backpropagation". Searching MATH 131 Lessons 7–9 for "chain rule", "reverse" and "automatic diff" finds only Lesson 8's least-squares line ("Differentiate each squared term with the chain rule") and its derivative along a line, "g′(t) = f_x p + f_y q".
   - **Fix target:** `data/cs370.js`, ml7. The paragraph already states the rule and gives an example, so a gloss is enough: "…and the chain rule says the contributions add, one term for each path (MATH 131 Lesson 8 added two such terms in g′(t) = f_x p + f_y q): for f = a × a + a, …" and "(it is *reverse-mode automatic differentiation*, described before that by others; MATH 131's optional lesson on automatic differentiation covers it, if you read it, and nothing here depends on it)".

2. **CS 380 Lesson 7 calls the file permission bits "the mode bits" of CS 310 Lesson 1, where "mode bit" means user/kernel mode**
   - **Where:** cs380, sc7 (Lesson 7, "Access control and side channels"), the Unix permissions paragraph; `data/cs380.js` line 1001. Also the key term "Setuid", line 1056.
   - **Quote:** "Unix uses a compact ACL. CS 310 Lesson 1 introduced the mode bits; here is the whole check." Key term: "Setuid: A file mode bit that makes a program run with its owner's user ID rather than the caller's."
   - **Problem:** In CS 310 Lesson 1 the only "mode bit" is the processor's. The file bits are introduced there as "permission bits". A student who follows the citation finds a different thing under that name.
   - **Evidence:** CS 310 Lesson 1: "Hardware makes this possible with a mode bit. In kernel mode the processor can do anything" and, for files, "0644 is its permission bits, in octal". "mode bit" occurs once in the CS 310 dump, in that sentence.
   - **Fix target:** `data/cs380.js`, sc7: "CS 310 Lesson 1 introduced a file's nine permission bits (the 0644 in its shell); here is the whole check." Key term: "Setuid: A permission bit on a program file that makes it run with its owner's user ID…". If "mode" is kept, add "(Unix calls a file's permission bits its mode; no relation to the processor's user/kernel mode bit of CS 310 Lesson 1)".

3. **CS 365 Lesson 6 introduces `mv` as new and expands it differently from CS 230 Lesson 4**
   - **Where:** cs365 (elective), cp6 (Lesson 6, "Register allocation and the back end"), the instruction-selection paragraph; `data/cs365.js` line 1607.
   - **Quote:** "Two more pseudo-instructions appear below: mv rd, rs copies one register to another (it is addi rd, rs, 0), and neg rd, rs is sub rd, zero, rs."
   - **Problem:** CS 230 Lesson 4, which this lesson cites three times, already introduced `mv`, and as shorthand for a different instruction.
   - **Evidence:** CS 230 Lesson 4: "There's no "move" or "load constant" instruction: addi x5, x0, 42 puts 42 in x5 (adding to x0, which is always 0), and add x5, x6, x0 copies x6. The assembler accepts li and mv as shorthand for these."
   - **Fix target:** `data/cs365.js`, cp6: "Two pseudo-instructions appear below: mv rd, rs, which CS 230 Lesson 4 met (the assembler emits addi rd, rs, 0, which does the same as that lesson's add rd, rs, x0), and one new one, neg rd, rs, which is sub rd, zero, rs." Alternatively change `data/cs230.js` ar4 to "…and addi x5, x6, 0 copies x6", which is what assemblers emit.

4. **CS 320 Lesson 3 says `nonlocal` hasn't been introduced; CS 102 Lesson 5 taught it**
   - **Where:** cs320, tc3 (Lesson 3, "Regular expressions and minimal DFAs"), the note after the `thompson` code; `data/cs320.js` line 516. The sentence was reworded in round 6.
   - **Quote:** "(Python's nonlocal statement would let the inner functions assign to pos directly; the one-element lists avoid a keyword this course hasn't introduced.)"
   - **Problem:** Read as "the degree", it contradicts CS 102; read as "CS 320", it is true of nearly every Python keyword and still tells the student the keyword is new. CS 360 Lesson 3 later assumes it from CS 102 Lesson 5 ("and why nonlocal can change one").
   - **Evidence:** CS 102 Lesson 5, "### Closures": "To change a captured variable, declare it nonlocal:" with a `make_counter` example, followed by a paragraph "nonlocal or global?".
   - **Fix target:** `data/cs320.js`, tc3: "(CS 102 Lesson 5's nonlocal statement would let the inner functions assign to pos directly; one-element lists do the same job without a declaration in each function.)"

5. **"MAC" has two unrelated meanings in two courses taken alongside each other, with no note in either**
   - **Where:** cs380, sc3 (Lesson 3, "Hashes, MACs and passwords"), section "Message authentication codes" (`data/cs380.js` line 405), and first use in sc2; cs330, nw2 (Lesson 2, "The link layer"), section "Ethernet and MAC addresses".
   - **Quote:** CS 380: "A message authentication code (MAC) does. With a shared key k, the sender computes a tag t = MAC(k, m)". CS 330: "A MAC address (media access control address) is 48 bits".
   - **Problem:** Both courses are Spring of Year 3, in no fixed order, and CS 380 Lesson 8 goes on to discuss networks. Round 6 added notes for every other clash of this kind (trap, dirty, CNF, nonce, frame, journal, α, λ); this one has none.
   - **Evidence:** "MAC" appears 26 times in the CS 380 dump and 13 times in the CS 330 dump. Searching CS 380 for "MAC address", "media access" and "Ethernet", and CS 330 for "message authentication", finds nothing.
   - **Fix target:** `data/cs380.js`, sc3, after the definition: "(No relation to the MAC addresses of CS 330, the networks course taken alongside this one, where the letters stand for media access control.)"

Seen in passing, outside the five checks: `data/cs340.js` line 901 (db5, B+ trees, new in round 6) has a doubled word, "The the subtree left of k_i holds keys less than k_i".

### Response

1. **Fixed** in `data/cs370.js` (ml7): the first citation now points to MATH 131 Lesson 8's two-term derivative along a line, and the second names MATH 131's optional automatic-differentiation lesson as optional reading that nothing depends on.
2. **Fixed** in `data/cs380.js` (sc7): the sentence now says "a file's permission bits (the 0644 in its shell listing)", and the Setuid key term says "a permission bit on a program file".
3. **Fixed** in `data/cs365.js` (cp6): `mv` is now introduced as the instruction CS 230 Lesson 4 met, with a note that `addi rd, rs, 0` does the same as that lesson's `add rd, rs, x0`; only `neg` is presented as new.
4. **Fixed** in `data/cs320.js` (tc3): the note now cites CS 102 Lesson 5's `nonlocal` and says the one-element lists do the same job without a declaration.
5. **Fixed** in `data/cs380.js` (sc3): a one-sentence note after the definition says the term has no relation to CS 330's MAC addresses.

The doubled "The the" in `data/cs340.js` (db5) is fixed.

---

## Degree audit: the Year 3 optional lessons

I read all 18 new optional lessons (cs310 timeshare, gatekeeper; cs320 hilbert, codelaw; cs340 txhist, blacklist; cs350 filmgpu, whosees; cs330 packets, shutdown; cs360 typehist, whofor; cs370 symbolic, oversight; cs380 sechist, stockpile; cs365 parsehist, benchgame) in full, with their key terms, quizzes (answer index and `why` taken from the data files) and source lists, against dumps of every course in the degree. For each reference to a core lesson, sidebar or other course I found the passage it points to (all 54 in-page links resolve, and every "Lesson N" link text matches its target's number). I compared each story with every other lesson that tells it (CTSS/Multics/Unix, ARPANET and email, Turing/Church/Gödel 1931–36, Russell 1901, AI winters and Dartmouth, AlexNet, Gender Shades, Morris worm, WannaCry, CrowdStrike, ACID/System R, the ACM Code, Goodhart's law, overfitting), compared the 96 key terms with same-named terms elsewhere, checked all 72 quiz questions against the lesson's own notes, checked that every source id exists in `CSA.sources` with an access label, and compared fields, length and structure with the Year 2 and Year 4 optional lessons. All 72 quiz answers are correct and answerable from the notes, no source id is missing, the field set and the "Discussion questions" section match the older lessons, and no lesson assumes a same-term course, an elective or a later course without a gloss. Not checked: facts about 2025–26 events that cannot be confirmed offline (for example the Windows 10 consumer update extension to October 2027 in gatekeeper and the Access Now 2025 counts in shutdown). The eight items below are what remains, most serious first.

1. **"Lesson 1's list is theirs": the core list is not Saltzer and Schroeder's eight**
   - **Where:** cs380, sechist, section 3 "A mathematical model of secrecy", last paragraph (`data/cs380.js` line 1257).
   - **Quote:** "It surveyed the mechanisms and stated eight design principles. Lesson 1's list is theirs."
   - **Problem:** Lesson 1's list has eight entries, so a student will match them one to one, but they are not the paper's eight. Lesson 1 includes defense in depth, which is not one of Saltzer and Schroeder's principles, and leaves out their "least common mechanism".
   - **Evidence:** cs380 Lesson 1, "Design principles": "In 1975 Jerome Saltzer and Michael Schroeder listed design principles for protection systems ... The most important:" followed by Least privilege, Defense in depth, Fail-safe defaults, Complete mediation, Economy of mechanism, Open design, and "Separation of privilege ... and psychological acceptability ... complete the list." The 1975 paper's eight are economy of mechanism, fail-safe defaults, complete mediation, open design, separation of privilege, least privilege, least common mechanism and psychological acceptability.
   - **Fix target:** `data/cs380.js`, sechist: "It surveyed the mechanisms and stated eight design principles. Seven of them are in Lesson 1's list; the eighth, least common mechanism, says to share as little machinery between users as possible. (Defense in depth, also in Lesson 1, is older military advice and not from this paper.)" The same root is in core Lesson 1 (lines 120–128), where "complete the list" presents defense in depth as one of theirs; a matching edit there would be "Defense in depth (not from their paper, but always listed with them)".

2. **CS 240's ethics lesson is said to be "about exactly this situation", and it is not**
   - **Where:** cs365, benchgame, section 6 "What to do", last bullet (`data/cs365.js` line 1906).
   - **Quote:** "Notice impossible targets. When requirements can't all be met honestly, the honest report is that they can't. CS 240's optional ethics lesson and the software engineering code it discusses are about exactly this situation."
   - **Problem:** The CS 240 lesson is about disclosing known defects and putting the public before the client (the Post Office Horizon case). It says nothing about targets, deadlines or requirements that can't all be met.
   - **Evidence:** cs240 seethics ("Professional responsibility: the Software Engineering Code and the Horizon scandal"). I searched its text for target, deadline, estimate, impossible, unrealistic, pressure and schedule and found none. What it takes from the code: "disclose to appropriate people or authorities any actual or potential danger to the user, the public or the environment", adequate testing, and being "honest about the limits of their own knowledge".
   - **Fix target:** `data/cs365.js`, benchgame: "CS 240's optional ethics lesson covers what comes next: the Software Engineering Code puts the public interest ahead of the employer's, and asks engineers to disclose dangers they know about."

3. **ACM Code paraphrase in oversight changes what the Code says**
   - **Where:** cs370, oversight, section 5 "Making the loop real", last paragraph (`data/cs370.js` line 1773).
   - **Quote:** "The ACM Code of Ethics (CS 100 Lesson 3) asks for extraordinary care with systems whose errors harm people."
   - **Problem:** The Code's "extraordinary care" sentence (principle 2.5) is about machine learning systems specifically: "Extraordinary care should be taken to identify and mitigate potential risks in machine learning systems." The lesson's own main case is one where it stresses "Robodebt used no machine learning." CS 100 Lesson 3 also never mentions this sentence, so the parenthesis sends students to a lesson that doesn't contain it.
   - **Evidence:** cs100 Lesson 3 presents principles 1.1–1.7 and, of the professional responsibilities, only "do high-quality work, and give honest and thorough evaluations of systems, including their risks". cs450 promises quotes principle 2.5 accurately ("comprehensive and thorough evaluations of computer systems and their impacts, including analysis of possible risks").
   - **Fix target:** `data/cs370.js`, oversight: "The ACM Code of Ethics (introduced in CS 100 Lesson 3) asks professionals to avoid harm (principle 1.2) and to give thorough evaluations of systems and their risks, and it singles out machine learning systems as needing extraordinary care (principle 2.5)."

4. **A report named by title in the notes is not in the sources list (and two smaller gaps)**
   - **Where:** cs340, txhist, section 4 "Measuring it", last paragraph (`data/cs340.js` line 1748; sources at line 1778). Also cs320, codelaw, section 4 (`data/cs320.js` line 1556), and cs310, gatekeeper, section 2 (`data/cs310.js` line 1530).
   - **Quote:** txhist: "His 1985 report "Why Do Computers Stop and What Can Be Done About It?" examined real outages of fault-tolerant systems and found that hardware ... was no longer the main cause." codelaw: "An anonymous open letter, claiming to be from the attacker, made exactly this argument ... the 3.6 million ether was the writer's "legitimate and rightful ether"". gatekeeper: "In April 2025 the European Commission fined Apple 500 million euros for still restricting what developers could tell their customers."
   - **Problem:** txhist states a finding of a named report that no listed source is. codelaw quotes a document directly that is not among its nine sources. gatekeeper cites the French authority's decision as a source (`adlc25`) but gives the Commission's decision, with its figure, no source; `dma` is the 2022 regulation and cannot support a 2025 fine.
   - **Evidence:** txhist sources: ibmsabre, eswaran76, gray81, haerder83, anon85, mohan92, turinglist, gray07search. `grep -i "why do computers stop" data/program.js` finds nothing. codelaw sources: lessig06, szabo97, ethgas, atzei17, ethfork16, secdao17, rice53, acm, eip999.
   - **Fix target:** `data/program.js`: add entries for Gray's 1985 Tandem Technical Report 85.7, for the open letter (or cite a source that reproduces it), and for the Commission's April 2025 decision, each with an access label; add the ids to the three `sources` lists in `data/cs340.js`, `data/cs320.js` and `data/cs310.js`. If no stable copy of the open letter can be cited, drop the direct quotation and paraphrase.

5. **txhist introduces Gray's move to Tandem twice, the second time as news**
   - **Where:** cs340, txhist, sections 3 and 4 (`data/cs340.js` lines 1740 and 1746).
   - **Quote:** Section 3: "In 1981 Gray, by then at Tandem Computers, presented a paper at a database conference". Section 4: "In 1985 Gray, who had moved to Tandem Computers, a company whose machines were built to keep running when parts failed, wrote up".
   - **Problem:** The reader is told in section 3 that Gray is at Tandem with no explanation of what Tandem is, then told in section 4 that he "had moved" there, with the explanation. It reads as two moves, or as a move between 1981 and 1985.
   - **Evidence:** Both sentences are in the same lesson; nothing in core Lessons 7 or 8 mentions Tandem.
   - **Fix target:** `data/cs340.js`, txhist. Section 3: "In 1981 Gray, who had moved to Tandem Computers, a company whose machines were built to keep running when parts failed, presented a paper ...". Section 4: "In 1985 Gray wrote up, with about two dozen colleagues ...".

6. **"Human in the loop" is defined differently from CS 100's key term**
   - **Where:** cs370, oversight, key terms (`data/cs370.js` line 1783).
   - **Quote:** "Human in the loop: An arrangement in which a person must review or approve an automated system's output before it takes effect."
   - **Problem:** CS 100 defines the same term as a person, with "can" in place of "must" and no "before it takes effect". The difference between the two is the subject of this lesson, but the lesson never says it is tightening the earlier definition.
   - **Evidence:** cs100 Lesson 5 key term (`data/cs100.js` line 392): "Human in the loop: A person who can review and override automated decisions."
   - **Fix target:** `data/cs370.js`, oversight key term: "Human in the loop: A person who can review and override an automated system's decisions (CS 100 Lesson 5), or the arrangement that gives them that role. This lesson asks when the review is real: done before the output takes effect, with independent evidence and enough time."

7. **Year 3 lessons are about 43% longer than the Year 2 and Year 4 ones for about the same stated minutes**
   - **Where:** `minutes` and `notes` of all 18 lessons.
   - **Quote:** For example cs320 codelaw: `minutes: 60` with 1,954 words of notes; cs370 oversight: `minutes: 60` with 1,930 words.
   - **Problem:** The Year 3 lessons average 1,749 words (range 1,467–1,954) and 57 minutes (50–60). The older ones were budgeted at about 24 words per stated minute; these come to about 31. Their summaries are also longer (214–350 characters against 170–265).
   - **Evidence:** Year 2 optional lessons: 16 lessons, average 1,223 words (1,046–1,528), average 51 minutes (45–60). Year 4: 14 lessons, average 1,222 words (1,031–1,377), average 51 minutes (45–55). cs220 matchethics, the longest older lesson at 1,528 words, is set at 60 minutes. `scripts/lesson_time.js` covers core lessons only, so nothing checks this.
   - **Fix target:** The nine course data files: either raise `minutes` to match the older ratio (about 70–80 for the 1,700–1,950-word lessons) or leave the numbers and accept the difference knowingly. The content is not padded, so I would not trim.

8. **ACM Code tie-in: one ethics lesson has none, and the rest cite it without principle numbers**
   - **Where:** cs350 whosees (no mention, and `acm` is not in its sources, `data/cs350.js` line 1021); closing paragraphs of cs320 codelaw, cs340 blacklist, cs330 shutdown, cs360 whofor, cs380 stockpile and cs365 benchgame.
   - **Quote:** shutdown: "The ACM Code of Ethics (CS 100 Lesson 3) puts the public good first and tells professionals to obey rules "unless there is a compelling ethical justification to do otherwise"." stockpile: "tells computing professionals to avoid harm and to design and implement systems that are robustly secure, and treats the public good as the first consideration." codelaw: "holds professionals responsible for the consequences of systems they build."
   - **Problem:** The older optional lessons that use the Code name the principle. Of the eight Year 3 ethics lessons that cite it, only gatekeeper does ("principle 1.6"). Three of them attribute to "CS 100 Lesson 3" content that lesson never presented (the public good as the first consideration, principle 2.3 on rules, principle 2.9 on security), so a student who follows the link can't find it. whosees is the only one of the nine with no tie to the Code, although principle 1.4 fits it directly.
   - **Evidence:** cs102 oss: "(principles 1.1 and 1.5)"; math121 cryptoethics: ""respect privacy" (1.6)"; cs430 objectives: "principle 1.2, "avoid harm""; cs491 afterlife: "a principle in 2018 (3.7)"; cs450 promises: "(principle 1.3) ... (principle 2.5)". cs100 Lesson 3 covers 1.1–1.7 plus "do high-quality work, and give honest and thorough evaluations of systems". (Seven of the eight Year 2 ethics lessons don't cite the Code at all, so whosees matches those; it is the odd one out only within Year 3.)
   - **Fix target:** Add numbers in place: codelaw (1.2 and 2.5), blacklist (1.2, 1.4, 1.6), shutdown (the Preamble and 3.1 for the public good; 2.3 for the quotation), whofor (1.4), stockpile (1.2, 2.9, 3.1), benchgame (1.3, 2.5), and change "(CS 100 Lesson 3)" to "(introduced in CS 100 Lesson 3)" where the principle cited is not one that lesson covered. In `data/cs350.js` whosees, add to "What to take from this": "The ACM Code of Ethics (introduced in CS 100 Lesson 3) asks professionals to be fair and take action not to discriminate (principle 1.4), which includes making systems as inclusive and accessible as possible. A test set is where that starts." and add `"acm"` to its sources.

### Response

1. **Fixed** in `data/cs380.js`: sechist now says seven of the paper's eight principles are in Lesson 1's list and names the eighth; core Lesson 1 marks defense in depth as not from the paper and no longer says the last two "complete the list".
2. **Fixed** in `data/cs365.js` (benchgame): the sentence now says what CS 240's optional lesson does cover (public interest ahead of the employer's, disclosing known dangers).
3. **Fixed** in `data/cs370.js` (oversight): the paragraph now cites principle 1.2 and principle 2.5 as the Code states them, with "introduced in CS 100 Lesson 3".
4. **Fixed.** Added sources `gray85stop` (Gray's Tandem Technical Report 85.7) to txhist and `ecdma25` (the Commission's 23 April 2025 press release) to gatekeeper. In codelaw the open letter is now paraphrased, with no direct quotation, since no stable copy could be cited.
5. **Fixed** in `data/cs340.js` (txhist): Tandem is introduced once, with its explanation, at the 1981 paper.
6. **Fixed** in `data/cs370.js` (oversight): the key term now starts from CS 100 Lesson 5's definition and says how this lesson tightens it.
7. **Fixed** by raising `minutes` to the older lessons' ratio of about 25 words per stated minute, rounded to 5: the 18 lessons are now 60 to 80 minutes (average 71). Nothing was trimmed.
8. **Fixed.** Principle numbers added in codelaw (1.2, 2.5), blacklist (1.2, 1.4, 1.6), shutdown (3.1, 2.3), whofor (1.4), stockpile (1.2, 2.9, 3.1) and benchgame (1.3, 2.5), with "introduced in CS 100 Lesson 3" where the principle is not one that lesson presents. whosees gained a closing paragraph on principle 1.4 and the `acm` source.

All checks pass after these edits (`validate_content.js`, `check_problems.py`, `test_dump_course.js`).
