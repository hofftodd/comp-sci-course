# Student review: Year 3 Fall

*Round 6, the first to include the optional history and ethics lessons. Written by student agents started with no context, using the prompt in `CLAUDE.md`; the term was split between them, so each part has its own background paragraph and its own numbering (items are cited as A12, B40 and so on). Saved unedited.*

## Part A: CS 310 and CS 320

I am a third-year student. Before this term I completed CS 100, WRIT 100, CS 101, CS 102, MATH 120, MATH 121, MATH 130, MATH 131, PHYS 150, CS 201, CS 210, MATH 220, MATH 230, CS 220, CS 230, CS 240 and PHYS 250. I read the full dumps of cs310 and cs320 in lesson order and tried every quiz and practice problem in my head. I did not run any of the code. Nothing stopped me outright, so no item is marked "(blocking)"; the two problems where I had to guess what was intended are items 4 and 13.

### CS 310 Operating Systems

#### os1: What an operating system does

1. "whether the child exited normally or was killed by a signal" — "signal" is not explained here, and I don't remember it from CS 210 Lesson 8. It comes back in Lesson 6 ("it sends the process a signal that kills it"), again with no explanation of what a signal is or who sends it.

2. The shell code calls `close(fd)` after `dup2(fd, 1)`, but the "new pieces" paragraph explains `open`, `dup2`, `strtok` and `execvp` and never mentions `close`. Lesson 7 then says "open, read and write are system calls CS 210 Lesson 8 introduced, and two new ones complete the set: … lseek moves the offset, and close releases the descriptor". So `close` is called new in Lesson 7 after being used unexplained in Lesson 1, and `open` is called old in Lesson 7 after being explained as new in Lesson 1.

#### os2: CPU scheduling

3. "gave each process a share of the processor in proportion to its weight … since version 6.6 it uses a related algorithm, EEVDF" — I wasn't told what a process's "weight" is or where it comes from. EEVDF is an unexpanded acronym with no description.

#### os3: Threads and concurrency

4. Practice 4: "At most how much faster than one thread can it be on 8 cores, if the other threads can keep doing their own work while one holds the lock?" — I couldn't tell which calculation is wanted. The notes give the limit "1/(1 − p)", which gives 5 here. CS 230's Amdahl formula with 8 cores gives about 3.3. I don't understand how the "if the other threads can keep doing their own work" clause chooses between them.

#### os5: Semaphores and deadlock

5. "kill a process, or roll back a transaction and retry it … they keep a wait-for graph of transactions" — "transaction" and "roll back" are used as known terms, but they belong to CS 340, which I haven't taken. Quiz Q6 asks about them. I could answer by matching the sentence, without knowing what a transaction is.

6. "its idea of checking a 'safe' state survives, for example in admission control for real-time systems" — "admission control" is not defined until Lesson 6. "Real-time system" is never defined; it also appears in the Lesson 4 sidebar as "real-time operating system".

#### os7: File systems

7. "they write new versions elsewhere and then switch a single root pointer, which also makes snapshots nearly free" — "snapshots" isn't explained. I also don't see what the "single root pointer" points to, since the lesson's file system has a superblock, bitmaps and an inode table, not a single tree.

8. CODE inode_fs: "store in it the numbers of the further data blocks, as 4-byte little-endian integers". The hint shows how to read them back (`int.from_bytes(block[4*k:4*k+4], "little")`), but nothing shows how to produce the 4 bytes from an integer.

#### os8: I/O, storage and virtualization

9. Practice 3: "Compare RAID 0, RAID 1 (two mirrored pairs, striped) and RAID 5 in writes per second." — The notes describe RAID 1 only as "keep two copies of every block … capacity is N/2". They never describe mirrored pairs striped together, and never say how many I/Os a mirrored write costs. I had to guess the RAID 1 figure.

10. "The guest kernel runs in user mode." — If the guest kernel is in user mode, I don't understand what mode the guest's own user programs run in. I also don't see how the guest kernel stays protected from them, or how a guest program's system call reaches the guest kernel instead of the hypervisor.

11. "instead of the hypervisor maintaining 'shadow' page tables in software" — shadow page tables are named as the thing being replaced but never explained. I also can't tell what "guest physical" addresses are from the one clause "guest virtual to guest physical to host physical".

#### timeshare (optional): From batch jobs to time-sharing

12. "In November 1961 they demonstrated the Compatible Time-Sharing System (CTSS) … CTSS's scheduler was the first multi-level feedback queue", but Lesson 2 says the MLFQ was "first used in the CTSS system at MIT in 1962". I can't tell which year is meant.

### CS 320 Theory of Computation

#### tc2: Nondeterminism

13. "the union NFA with states {0, 1, 3, 4} (0 the new start, ε-moves to 1 and 3; 1 loops on a; 3 →_a 4 →_b 3) accepts, up to length 4, exactly ε, a, aa, ab, aaa, aaaa and abab" — the notes never say which states accept, so I couldn't check the list. The accepting set {1, 3} appears only later, in practice problem 3. Also, "(ab)*" is written here before Lesson 3 defines that notation; only "a*" gets a gloss.

#### tc3: Regular expressions and minimal DFAs

14. "the NFA has O(m) states and transitions, and Lesson 2's simulation matches a string of length n in O(mn) time" — but Lesson 2 said "the simulation takes O(|w| · |Q|²) time in the worst case". With |Q| = O(m) that would be O(n·m²). I don't see where the extra factor of m went.

15. Sidebar: "The load balancer's health check used the home page, so every server was taken out of service." — I don't know what a load balancer or a health check is, so I couldn't follow why one slow page took every server down.

#### tc5: Context-free grammars and parsing

16. "since Python 3.9, a 'PEG' grammar, a close relative of recursive descent", and in Lesson 6 "the LL and LR grammars that parser generators accept" — PEG, LL and LR are named with no explanation of what they stand for or how they differ from the grammars in the lesson.

17. CODE expr_eval: "Raise ValueError for any malformed input (bad characters, missing operands, unbalanced parentheses, empty input)" — it doesn't say what `1/0` or `5%0` should do: whether that counts as malformed input or whether Python's ZeroDivisionError should come through.

#### tc7: Turing machines

18. Sidebar: "answers Hilbert's Entscheidungsproblem ('decision problem') negatively" — the core lesson never says what the Entscheidungsproblem asks. It is stated only in the optional Hilbert lesson.

#### tc8: Undecidability and complexity

19. "EXPTIME (exponential time, the union of TIME(2ⁿᵏ))" — I can't tell whether the exponent is n^k or n·k, or what is being unioned over. "P" was written out as TIME(n) ∪ TIME(n²) ∪ ⋯, but this wasn't.

20. Practice 4: "which independent set corresponds to the assignment x₁ = true, x₂ = false, x₃ = false?" — in the first clause both x₁ and ¬x₃ are true under this assignment, so two independent sets fit. The notes say only "pick one true literal from each clause". The "first true literal" rule appears only in the CODE problem.

#### hilbert (optional): Hilbert's question

21. "So, if the system is sound, the statement is true and unprovable", and later "Suppose some formal system were sound and complete" — "consistent" and "complete" are defined, but "sound" is not. I don't know how it differs from consistent.

### Across courses

22. Both courses lean on optional lessons from earlier courses as if everyone took them. CS 320 Lesson 8 opens with "MATH 120's optional history lesson told the story", and the Hilbert lesson cites "MATH 120's optional lesson" twice. CS 310's gatekeeper lesson cites "CS 230's optional lesson on the physical cost of hardware". If I skipped those, the references give me nothing.

23. "Trap" means two unrelated things this term. In CS 310 Lesson 1 it is "an exception (also called a trap or fault)", and it recurs in "trap table" and "trap-and-emulate". In CS 320 Lesson 1 it is "a dead state (or trap state)". Neither course mentions the other meaning.

24. Both courses point forward to courses I haven't taken for ideas they then use: CS 310 with "databases (CS 340)" for transactions (item 5) and "CS 380 studies them"; CS 320 with "CS 360 builds on it", "CS 410" and "CS 450". Only the CS 340 reference left me unable to follow the text.

## Part B: CS 340 and CS 350

I am a third-year student. Before this term I completed CS 100, WRIT 100, CS 101, CS 102, MATH 120, MATH 121, MATH 130, MATH 131, PHYS 150, CS 201, CS 210, MATH 220, MATH 230, CS 220, CS 230, CS 240 and PHYS 250. I read the full dumps of CS 340 (Databases) and CS 350 (Computer Graphics), in order, and tried every quiz and practice problem. I could not look at my earlier courses' texts, so where a lesson cites an earlier lesson for something, I took the citation on trust.

### CS 340 Databases

#### db1: The relational model

1. "The usual fix is to identify each value by its attribute name instead of its position: a tuple is a function from attribute names to values … so the product definition is this one with a column order chosen". I had to read this several times. I still don't see which of the two definitions is "the" definition of a relation for the rest of the course; the key terms give only the Cartesian-product one.

#### db2: SQL I: tables, queries and joins

2. "sid INTEGER NOT NULL REFERENCES students(sid)" with "PRIMARY KEY (sid, cid)". The lesson never says whether a primary-key column may be NULL. Lesson 4 later relies on it ("sid can't be NULL"), and the Lesson 1 problem `integrity` treats NULL in a key column as a violation, but no rule is stated.
3. "db.execute("PRAGMA foreign_keys = ON")". The quirks section explains what this particular line does, but not what a PRAGMA is. The word returns in Lesson 8 ("PRAGMA journal_mode", "PRAGMA secure_delete") as if it were known.

#### db3: SQL II: grouping, subqueries, views and parameters

4. "enrolled (sid INTEGER REFERENCES students, cid TEXT REFERENCES courses, …)". Lesson 2 wrote "REFERENCES students(sid)". Here the column is left out with no comment, and I don't know which column is then referenced or whether the two forms mean the same.
5. "ROUND(AVG(grade), 1)". ROUND is used in the GROUP BY example without being introduced. It is only explained later, in the `sql_grouping` problem.
6. "SELECT 1 FROM enrolled e WHERE e.sid = s.sid AND e.grade >= 90". I didn't understand what selecting the constant 1 means, or why it is 1 and not a column.
7. "GROUP BY s.sid, s.name". I worked out that name must be listed because it is in SELECT, but not why sid is also there when it isn't selected.
8. "WITH RECURSIVE needed(cid) AS (". The earlier CTE was written "WITH course_avg AS (" with no parenthesised list. The "(cid)" after the name isn't explained.
9. "it computes the transitive closure of the relation "needs": the smallest transitive relation containing it". "Smallest … containing it" is given in half a sentence. I couldn't tell whether I was meant to know transitive closure from MATH 120, which is cited only for transitivity.

#### db4: Database design and normalization

10. "replace R by R₁ = X⁺ ∩ R … and R₂ = R − (X⁺ − X)". R has been a table until here, and is suddenly a set of attributes being intersected and subtracted. I had to infer that from the worked example.
11. "To check a table in BCNF, it is enough to check the FDs you were given, as long as they are FDs on that table's own attributes: if none of them violates BCNF, no implied FD does either." This is stated with no reason. Two paragraphs later, "to check a piece, you need the FDs that hold on its attributes, including implied ones" reads like the opposite. It took me a while to see that the first is about the original table and the second about pieces.
12. "So the split is lossless if and only if X ↠ R₁ − X." I can't follow the step from the sentence before it ("it adds nothing exactly when R already contains all those combinations") to this statement. The MVD definition is given in between, but the two aren't connected.
13. "for every nontrivial MVD X ↠ Y (Y not inside X, and X ∪ Y not all of R)". For FDs, trivial meant Y ⊆ X. I don't understand why X ∪ Y being all of R also makes an MVD trivial.
14. "Every FD X → Y is an MVD (there is only one Y value to combine)". I couldn't check this against the definition, which uses "the row that takes its Y values from t and its other values from u".
15. "every schema has a 3NF design that is both lossless and dependency preserving". No method for finding such a design is shown, so I can only take it on trust. Quiz Q6's answer repeats it.
16. `fd_keys` and `bcnf_decompose` hints: "(itertools.combinations)". The function is named with no description of what it returns or how it is called.

#### db5: Storage and indexing

17. "CS 310 Lessons 6–8 say more". I haven't taken CS 310 and it isn't one of this term's courses.
18. "An internal node holds up to m keys k₁ < ⋯ < k_n and n + 1 child pointers". Both m and n appear in one sentence, and I had to guess that n is the current number of keys and m the maximum.
19. "Nodes are typically about two-thirds full, so take a fanout of about 170." versus the earlier "every node except the root is kept at least about half full". No reason is given for two-thirds.
20. "db.executemany("INSERT INTO people (name, city, age) VALUES (?, ?, ?)", …". Lesson 2 only showed INSERT with no column list. Here the column list appears and id is left out. Nothing says the id is filled in automatically, though the later query "WHERE id = 42" assumes it was.
21. "….fetchone())   # (30, 40)". Only fetchall() was introduced in Lesson 2.
22. "SQLite sorts the result itself, building a temporary B-tree of the output rows". I don't see how building a tree sorts the rows; the lesson has only used trees for searching.
23. P3(c): "SELECT * FROM people WHERE name LIKE '%son'". The lesson never says whether or when an index can help a LIKE pattern. The only related statements are the leftmost-prefix rule for multi-column indexes and "a condition on a computed value … can't use an index". I couldn't answer this part from the lesson. (blocking for part c)
24. P2(b): "a B+ tree index on id of fanout 200 whose root is cached". The problem doesn't say whether the index is clustered (leaf holds the row) or holds rids (one more read for the row). My answer changes by one I/O depending on which, and parts (c) and (d) only raise the distinction afterwards.

#### db6: Query processing and optimization

25. "Each later pass merges M − 1 runs at a time into one … cost = 2B × (1 + ⌈log_(M−1) ⌈B / M⌉⌉)". The formula is given without saying why the number of merge passes is that logarithm; I had to reconstruct it.
26. "Even a terabyte sorts in two or three passes with a few gigabytes of memory." No calculation is shown, and I couldn't verify it without picking a page size and an M myself.
27. "partitions both inputs by a hash of the join column into M − 1 pieces written to disk". Why M − 1 and not M isn't said here. (The block nested loop bullet explains its M − 2; this one doesn't.)
28. "R ⋈ S on R.a = S.b: T(R) · T(S) / max(V(R, a), V(S, b)). Each R row matches about T(S) / V(S, b) rows, if its value occurs in S; dividing by the larger V assumes the column with fewer distinct values has its values among the other's." I can follow the case where V(S, b) is the larger. I can't follow why dividing by V(R, a) is right when that is the larger.
29. "print(step1, join_size(step1, 10_000, 10_000, 10_000))". The step-1 result has 5,000 rows, and the rule just given says V(σ(R), b) = min(V(R, b), T(σ(R))), which would make its V(sid) 5,000, not 10,000. The answer is the same because of the max, but the argument contradicts the rule stated a paragraph earlier.
30. "With Lesson 5's people table and a five-row cities(city, state) table: … SEARCH p USING AUTOMATIC COVERING INDEX (city=?)". At the end of Lesson 5, people had the index idx_city_age on (city, age). I don't understand why SQLite builds an automatic index on city if that index exists, so I don't know which state of the table is meant. The cities table is also never created, and the block is raw SQL rather than the Python used everywhere else, so I couldn't reproduce the plan.
31. "SQLite gathers them with the ANALYZE command". Named but not shown.
32. P4: "how many avoid a Cartesian product?". The notes give n! for left-deep orders and about 2ⁿ subsets, but nothing about counting orders that avoid products. I could only do it by listing all 24 orders.
33. `join_order` hint: "Represent sets as frozensets, or as bitmasks". Neither is explained here.

#### db7: Transactions and concurrency control

34. "db.execute("UPDATE accounts SET balance = balance + ? WHERE name = ?", (amount, dst))". The UPDATE statement has never been introduced. Lessons 2 and 3 covered CREATE TABLE, INSERT and SELECT only. DELETE (Lesson 8 sidebar, "DELETE removes a row") is never shown either.
35. "In SQL it starts with BEGIN and ends with COMMIT … or ROLLBACK". The example then uses none of these, only "with db:". The parenthesis says Python starts the transaction automatically, but I never see BEGIN or ROLLBACK actually written.
36. "testing it is NP-complete". The term isn't explained here and no earlier course is cited for it.
37. "a conflict edge T_i → T_j means T_j acquired a lock on the item only after T_i released its own, so T_i reached its last lock acquisition before T_j did, and ordering transactions by that moment gives the serial order". I couldn't follow why this ordering rules out a cycle; the conclusion is asserted in one clause.
38. "It is the same structure as the wait-for graph of threads and locks in CS 310 Lesson 5". I haven't taken CS 310.
39. "With locks, READ COMMITTED means holding X locks to commit but releasing S locks right after each read". Earlier: "releasing a lock right after each read lets the lost update through", and later "these three anomalies don't capture everything (lost updates … are not on the list)". I couldn't tell whether READ COMMITTED, or REPEATABLE READ, allows a lost update; the table doesn't say.
40. P4: "name the anomaly". The booking scenario fits both "phantom" (a new matching row changes the count) and "write skew" (check a condition, then write a different row). I couldn't decide which was wanted.
41. `lock_manager`: "An upgrade (a holder of S asking for X) is granted at once if the transaction is the only holder; otherwise it is queued." versus "A request is granted if it is compatible with every other holder … and the item's queue is empty". I couldn't tell whether an upgrade by the only holder is granted when other requests are already queued, nor where a queued upgrade sits relative to them.

#### db8: Recovery, and beyond relational databases

42. "take fuzzy checkpoints that record which pages are dirty". "Dirty" for a page isn't defined in this course. The only "dirty" defined is Lesson 7's "dirty read", which is something else.
43. "A file-system journal (CS 310 Lesson 7) holds the new versions of blocks". I haven't taken CS 310.
44. "If it undid them again and logged second CLRs, the count would stop matching the updates undone." This only made sense after the A, B, C example that follows. The notes' own recover function does exactly this ("leaves this case out"), so for a while I thought the notes' code was simply wrong.
45. Q3: "The log holds <T1, X, 5, 8>, <T1 COMMIT>, <T2, X, 8, 3>". The angle-bracket notation isn't used anywhere in the notes, which write ("UPDATE", "T1", "A", 100, 70). I guessed the fields were transaction, item, old, new.
46. "a transaction touching several partitions then needs a coordination protocol such as two-phase commit". Named only. It is easy to confuse with Lesson 7's two-phase locking, and nothing says they are unrelated.
47. "Dynamo-style stores choose availability and eventual consistency … if R + W > N …, every read set overlaps every write set, so a read sees the latest acknowledged write." If one of the R replicas read has the new value and the others have old ones, the lesson doesn't say how the reader knows which is the latest.
48. `kv_store`: "truncate the file to the end of the last good record". How to truncate a file isn't shown in the prompt or the hint, which covers only getsize, seek and readline.
49. `kv_store`: "in the style of Bitcask". Bitcask isn't explained.

#### blacklist: Records that accuse

50. "("possible fraudster", "gang nominal")". "Gang nominal" isn't explained.
51. "verified INTEGER NOT NULL DEFAULT 0 CHECK (verified IN (0, 1))" with "REFERENCES people(person_id)". The people table isn't defined anywhere in the lesson. (DEFAULT is explained.)

### CS 350 Computer Graphics

#### gr1: Images and color

52. "Apart from the short straight segment near black (which avoids an infinitely steep curve at 0), this is close to L = c^(2.2)." The formula has exponent 2.4, and the text says it is close to 2.2 without saying why they differ. The key term then says "roughly linear light to the power 1/2.2".
53. "It's then simpler to store premultiplied alpha … Then over becomes C_p = F_p + (1 − α_F) · B_p, with combined opacity α_C = α_F + (1 − α_F) · α_B." Both formulas are stated with no derivation. I can check that they reduce to the earlier formula when α_B = 1, but not where α_C comes from.
54. "the "first octant": slopes from 0 to 1". Octant isn't defined before this; I inferred "one of eight direction ranges" from the later "other seven octants".
55. "F(M) > 0 means the midpoint's y is smaller than the line's: the line passes beyond the midpoint, nearer to row y + 1". "Beyond" confused me with y pointing down. The figure caption says "passes above the midpoint … on the screen" for the opposite case, and I had to work an example to match the two.

#### gr2: Transformations

56. "this 3 × 3 matrix is a linear map of 3D space (a shear) that slides that plane along itself". Shear is mentioned once before ("Reflections and shears are matrices too") but never defined in this lesson.
57. "though games often store orientations as quaternions, four numbers that interpolate smoothly between orientations". "Interpolate" hasn't been used yet in this course (it is defined by use in Lesson 4).
58. "Writing out **a** · (**b** × **c**) gives exactly MATH 220 Lesson 4's cofactor formula for the matrix with rows **a**, **b**, **c**, which is A^(T) … Writing out the other two, (**c** × **a**) · **b** and (**a** × **b**) · **c**, gives the same six terms." The second claim is asserted; I had to expand all three by hand to believe it.
59. `transform3d` hint: "When A includes a reflection, det A is negative, and skipping the division would give the correct normal times −1". The notes never discuss reflections or negative determinants for normals; this appears only in the hint.

#### gr3: Viewing and projection

60. "The convention (OpenGL's, used throughout this course)". OpenGL isn't explained in the core lessons (only in the optional history lesson). The same applies to "Direct3D" in Lesson 4 and "OpenGL's original fixed-function pipeline" in Lesson 5; "fixed-function pipeline" is never explained.
61. "the view matrix has rows (**u**, −**u** · **e**), (**v**, −**v** · **e**), (**w**, −**w** · **e**) and (0, 0, 0, 1)". The notation "(**u**, −**u** · **e**)" for a four-entry row, three components and then a number, took me a while to read.
62. "for near and far distances n and f_(ar)" together with "we scale by f = 1/tan(fov_y/2)". f and f_(ar) are different things sitting in the same matrix, and n is elsewhere a normal. I misread the third row at first.
63. The depth code prints "(far + n) / (far - n) + 2 * far * n / ((far - n) * z)", but the text defines z_(ndc) = (Az + B)/(−z) with A = (f_(ar) + n)/(n − f_(ar)). The rearrangement from one to the other isn't shown. Lesson 4 later quotes a third form, "z_(ndc) = −A − B/z".
64. "A triangle that is partly inside is clipped: cut against the frustum's planes in clip coordinates, before the divide, into a smaller polygon that lies inside." How the cut is done isn't shown, nor how the resulting polygon (no longer a triangle) is then drawn by a rasterizer that only draws triangles. Lesson 4's pipeline step 2 says "Clip triangles against the frustum" as if I could.
65. "the shadow maps of real-time renderers". Shadow maps are never explained in the course.
66. P1: "a pinhole camera whose image plane is 1 cm behind the hole". The notes put the image plane in front of the eye and never mention a pinhole or a plane behind it. I assumed the same similar triangles apply.

#### gr4: Rasterizing triangles

67. "(With y pointing down the screen, E > 0 means **p** is on your right as you walk from **a** to **b**.)" and then "If the vertices are listed in the order that makes E(**a**, **b**, **c**) > 0, that means all three of E(**b**, **c**, **p**), E(**c**, **a**, **p**) and E(**a**, **b**, **p**) are positive." I couldn't see why the three edge functions are all positive inside without drawing it.
68. "They always add up to 1 (the three small triangles fill the big one)". That only makes sense for a point inside the triangle. The quiz says "of any point", and I don't see why the sum is 1 outside.
69. "The gradient of a weight makes this a simple test … changes at the constant rates **g** = (−(c_y − b_y), c_x − b_x)/A per pixel, and since λ_a grows toward the inside, **g** points from the edge into the triangle. So the edge is a left edge when g_x > 0". "Gradient" is used for a pair of rates without being named as MATH 131's gradient. The jump from "g_x > 0" to "interior lies on its screen-right side" took me several readings.
70. "The fix uses the fact that, after the divide, 1/w and q/w do vary linearly across the screen". This is stated as a fact with a numeric check only. I don't know why it is true.
71. "E is positive for triangles that look clockwise … So front faces have E < 0". I assumed "a mesh listed counterclockwise as seen from outside" still looks counterclockwise after Lesson 3's projection and y flip. The text says "it looks counterclockwise on the screen too", then says y points down, and I wasn't sure whether the flip had already been counted.

#### gr5: Shading and lighting

72. "cos θ ≈ e^(−θ²/2) and cosⁿ θ ≈ e^(−nθ²/2). The highlight's brightness depends on nθ²: halving θ divides θ² by 4, so n must be 4 times larger". The shininess exponent has been s until here and **n** is the normal. In this passage n is suddenly the exponent.
73. "With **l** and **v** both 30° from **n** but 90° apart around it, **n**–**h** is 22.2° and **r**–**v** 41.4°; with 10° instead of 30°, 7.11° and 14.11°." The numbers are given without calculation, and I couldn't reproduce them in my head.
74. "It is the model in OpenGL's original fixed-function pipeline." "It" follows three sentences about Taylor approximations; I assume it means Blinn–Phong.
75. "the four-times-larger exponent would bring them close". Not shown. By my own arithmetic (0.1853⁴ ≈ 0.0012 against 0.00079) they differ by half as much again, so I wasn't sure what "close" meant.
76. "In sRGB: (233, 143, 143)." Stated without the encoding step shown.
77. "Stripes that repeat every 1.5 pixels (frequency 2/3 per pixel) get only 1.5 samples per cycle: sampled at the pixel centres, they give exactly the same values as stripes repeating every 3 pixels". No example values are shown, and I don't see why the false pattern has period 3 in particular.
78. "The sampling theorem (Nyquist and Shannon) says that a pattern can be represented faithfully only if it is sampled more than twice per cycle". Stated without any reason for "twice".
79. "Modern games use physically based models that obey energy conservation". Neither phrase is explained.

#### gr6: Ray tracing

80. "A mirror sends the incoming ray off in the direction **R** = **d** − 2(**d** · **N**)**N**" versus Lesson 5's "**r** = 2(**n** · **l**)**n** − **l**". The two reflection formulas have opposite signs. I worked out that **l** points away from the surface and **d** toward it, but the text doesn't connect them.
81. "A triangle is a plane hit followed by Lesson 4's inside test, using barycentric coordinates in 3D." Lesson 4's edge function is defined only for 2D screen points; how to do the test in 3D isn't shown.
82. "For a camera elsewhere, use the look-at axes: **d** = normalize(x**u** + y**v** − **w**), from the eye." Given in one line, with no example.
83. "(flipped to face the incoming ray if **N** · **d** > 0)". When this happens for a sphere (the ray is inside it), and why flipping is right for shading, isn't explained.
84. "a ray typically visits about log₂ N levels instead of testing all N objects". How the tree of boxes is built, and why a ray doesn't have to go down both children, isn't explained.
85. "remove the resulting noise with filters (often trained neural networks)" and "real-time path tracing leans on denoisers". Where the noise comes from in "a few rays per pixel" is only explained two sections later, under path tracing.

#### filmgpu: Hours per frame, frames per second

86. "Jagged edges (Lesson 4's aliasing)". Aliasing is introduced in Lesson 5 ("### Aliasing and supersampling"), not Lesson 4.

### Across courses

87. CS 340 cites CS 310 three times as if it had been taken: "CS 310 Lessons 6–8 say more" (db5), "the wait-for graph of threads and locks in CS 310 Lesson 5" (db7) and "A file-system journal (CS 310 Lesson 7)" (db8). CS 310 is neither among my completed courses nor one of this term's two.
88. Both courses point forward to courses I can't check: "CS 370" and "CS 470" in CS 350's optional lessons, and "a later course on distributed systems" in db8. None is needed for a problem, but with the CS 310 citations I couldn't tell which references are background I was supposed to have and which are previews.
89. Both courses lean on tools from earlier courses by name only: "itertools.combinations", "heapq", "frozensets, or … bitmasks", "bisect" (CS 340), and "MATH 220's matmul" (CS 350). bisect and matmul are re-explained where used; the others aren't.
90. "Provenance" is defined in CS 340's blacklist lesson (who entered a record and from what source) and used in CS 350's gr6 sidebar for signed image records (C2PA). The meanings are compatible, but neither lesson mentions the other.
91. No problem in either course was impossible to start. The only parts I couldn't answer from the lesson alone are db5 P3(c) (item 23) and the truncation step of `kv_store` (item 48).
