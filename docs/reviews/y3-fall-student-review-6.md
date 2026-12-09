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

## Professor's response

*Each course was revised by its own professor agent, which also fact-checked the course's two optional lessons against their sources. Items are cited by part letter and number. Fixes that fell outside a course's main data file (programming-problem prompts and hints, and new or corrected source entries in `data/program.js`) were applied afterwards as the professors specified.*

### CS 310 Operating Systems

- **A1.** Lesson 1 now defines a signal where `waitpid`'s status first mentions one (a numbered notice the kernel delivers, with SIGINT, SIGTERM and SIGSEGV as examples, sent by the kernel itself or at another process's request through `kill`), and adds "Signal" to the key terms. Lesson 6's segmentation-fault step now names SIGSEGV and links back to Lesson 1.
- **A2.** Lesson 1's "new pieces" paragraph now explains `close(fd)` (it gives up the spare descriptor number; the file stays open through descriptor 1). Lesson 7's sentence was wrong about which calls were new and now says that CS 210 named `open`, `read` and `write`, Lesson 1's shell used `open` and `close`, and only `lseek` is new.
- **A3.** Lesson 2 now says where a process's weight comes from (its priority, the nice value; twice the weight means twice the processor time), expands EEVDF as "earliest eligible virtual deadline first" and says in one sentence how it chooses.
- **A4.** Lesson 3's notes now set the two calculations side by side: CS 230's formula assumes nothing else runs during the serial part, while under a lock the other threads keep working, so the limit is the smaller of 1/(1 − p) and the core count. Practice 4 now says which limit to use, asks for CS 230's figure as a second part, and its answer shows both (5 and 1/0.3 ≈ 3.3, recomputed).
- **A5.** Lesson 5 now defines a transaction (a unit of work that happens completely or not at all) and rolling back (undoing its changes and releasing its locks) in place, with a pointer to CS 340 Lesson 7 that says the lesson isn't needed here. Quiz Q6 is answerable from that text.
- **A6.** Lesson 5 now defines a real-time system (tasks must finish by deadlines) and admission control (check before accepting a task that all deadlines can still be met) in the sentence that uses them. The Lesson 4 Pathfinder sidebar glosses "real-time operating system" too.
- **A7.** Lesson 7 now says that a copy-on-write file system keeps everything in one tree of blocks under a root block, shows how a change copies the path up to a new root and then switches the one on-disk pointer to the root, and defines a snapshot as the old tree kept by keeping its root pointer.
- **A8.** The student is right, but the problem text is in `data/cs310-code.js`, which I was told not to edit. The exact change is in my final message (add `n.to_bytes(4, "little")` and its inverse to the prompt); until it is applied this item is not resolved.
- **A9.** Lesson 8's RAID 1 bullet now describes mirrored pairs with striping across the pairs (RAID 10) and states the cost: two I/Os per write, one per read. Practice 3's answer names the two I/Os.
- **A10.** Lesson 8 now explains that guest programs also run in user mode, that the hypervisor records a virtual kernel/user mode for each guest, how a guest program's system call traps to the hypervisor and is passed to the guest kernel's registered handler, and that the hypervisor protects the guest kernel by using different page tables in the two virtual modes.
- **A11.** Lesson 8 now defines guest virtual, guest physical and host physical addresses, explains why the guest's own page tables are unusable by the real hardware, and describes the shadow page table the hypervisor built before nested page tables existed. "Shadow page table" is added to the key terms.
- **A12.** The two dates were both right but described different events. CTSS was first demonstrated in November 1961 (multicians.org); its multi-level scheduler was published in the group's 1962 conference paper. Lesson 2 now says "first described in 1962 ... for their CTSS time-sharing system", and the optional lesson says the scheduler was described in a paper the following spring and that this is Lesson 2's 1962.
- **A22.** The gatekeeper lesson now states the point itself (a new computer costs energy, water and mined minerals, and the old one becomes waste) and mentions CS 230's optional lesson only as further reading "if you read it".
- **A23.** Lesson 1 now notes, where "trap" is defined, that CS 320's "trap state" is an unrelated use and that in this course a trap is always a transfer into the kernel.
- **A24.** The CS 340 reference that blocked the student is fixed under A5. "CS 380 studies them" in the gatekeeper lesson is a pointer only and the sentence defines what it needs ("bugs that attackers can use"), so I left it.

#### Fact-check of the optional lessons

Corrections made:

1. **timeshare / Lesson 2, CTSS date.** Old: Lesson 2 said the MLFQ was "first used in the CTSS system at MIT in 1962"; the optional lesson gave the demonstration as November 1961 with no link between the two. New: demonstration November 1961 on the IBM 709 with four users (multicians.org history page and Van Vleck's CTSS page), scheduler "first described in 1962" (Corbató, Merwin-Daggett and Daley 1962; this is also OSTEP's wording).
2. **timeshare, PL/I.** Old: Multics was written in PL/I "when operating systems were written in assembly". New: "when almost all operating systems were". Burroughs's MCP was already written in a high-level language, so the absolute claim was false.
3. **timeshare, first tree file system.** Old: "the first of its kind". New: "usually credited as the first of its kind". multicians.org describes the tree-structured file system but does not itself claim priority.
4. **timeshare, Multics dates.** Old: "MIT opened it to users later in 1969", Honeywell purchase undated. New: "opened it to paying users in October 1969", Honeywell "in 1970" (multicians.org).
5. **gatekeeper, the earlier tracking setting.** Old: "The choice had always existed, deep in the settings". New: "A switch that limited ad tracking had existed for years". The Limit Ad Tracking switch dates from an earlier iOS version, not from the start.
6. **gatekeeper, French fine.** Old: "In 2025". New: "In March 2025", with the authority's actual findings (implementation neither necessary nor proportionate; third-party apps had to show more consent screens than Apple's own; the privacy aim itself not at fault). Source: Autorité de la concurrence press release, decision 25-D-02 of 31 March 2025, 150 million euros.
7. **gatekeeper, Apple's payment rule.** Old: present tense "requires apps that sell digital goods to use its payment system". New: "has for most of that time required", since the lesson itself goes on to describe the rule being loosened in the EU.
8. **gatekeeper, refused apps.** Old: "Apple has refused apps that compete with its own". New: "has at times refused or restricted". I could not check individual cases against the listed sources, so I weakened the claim.
9. **gatekeeper, Windows 10 extended updates.** Old: "one further year of security updates, to October 2026, for 30 dollars or at no charge to those who sign in with a Microsoft account". New: first one year, later extended to October 2027; 30 dollars, or free for those who sign in with a Microsoft account and back up their settings to it. Source: Microsoft's end-of-support page and its Extended Security Updates page both now give 12 October 2027; Wikipedia's Windows 10 article records the extension.
10. **gatekeeper, CrowdStrike repairs.** Old: "Each machine had to be repaired by hand". New: "Many of the machines". Not every machine needed manual repair.
11. **gatekeeper, the 2009 EU undertaking.** Old: stated as fact that Microsoft "had earlier been obliged" to give equal kernel access. New: attributed to Microsoft ("It also said that a 2009 undertaking ..."), because that reading of the undertaking is Microsoft's own.
12. **gatekeeper, ACM Code.** Old: the Code asks professionals "to give users the ability to make informed choices". New: "to respect privacy (principle 1.6), which includes letting people understand what data is collected about them and give informed consent". acm.org refused the fetch (403), so this wording is from my knowledge of principle 1.6 and CS 100 Lesson 3's own quiz, which names principle 1.6; please confirm against the Code.

Checked and found correct: CTSS shut down in 1973, about 30 simultaneous users, the 7094's protection changes (two-mode operation, I/O trapped), the 1966 password and message-of-the-day mix-up, MAIL by Van Vleck and Morris (Van Vleck's pages); the six Multics papers at the 1965 Fall Joint Computer Conference, Bell Labs leaving in April 1969, the Halifax shutdown at the end of October 2000 (multicians.org); Atlas's 16K words of core, 96K (98,304) words of drum, 48-bit words, 512-word pages and 1962 commissioning (Wikipedia's Atlas article, in place of the paywalled paper); App Tracking Transparency's definition of tracking and iOS 14.5 (Apple Developer); Meta's 10 billion dollar estimate of February 2022 (news reports of the earnings call); the European Commission's 500 million euro fine on Apple of 23 April 2025 for anti-steering (news reports; the Commission's press page did not render); Windows 10's end of support on 14 October 2025 (Microsoft); Canalys's 240 million PCs, about a fifth of Windows 10 devices, December 2023 (news reports; canalys.com returned 403). Quiz answers in both lessons match the text, and the references to Lessons 1, 2, 6, 7 and 8 match those lessons. The gatekeeper lesson has no Epic v. Apple claims.

Not verified against a source and left as written, from general knowledge: McCarthy's 1959 memo and Strachey's 1959 paper (Wikipedia confirms Strachey's but does not date McCarthy's memo), GM-NAA I/O in 1956, Atlas's "learning program" and million-word address space (the paper is paywalled; Wikipedia gives the full 24-bit address as 2 million words, of which half was the user's), the 1965 date of MAIL (the source gives 1965 as the start of its range), Denning as an MIT doctoral student, Corbató's 1990 Turing Award and the summary of his lecture, Android 6.0 runtime permissions (2015), the 2017 removal of VPN apps in China, the Digital Markets Act's March 2024 date and listed duties, the seven-year update promises by Google and Samsung, the June 2025 EU five-year rule, the 8.5 million CrowdStrike figure, and "most users said no" to the tracking prompt (Wikipedia cites a 2021 Flurry figure of 96% of US users).

### CS 320 Theory of Computation

A13. Lesson 2 (tc2), "More closure properties": the union bullet now says that the accepting states are those of both old machines, and the example names the accepting set {1, 3}, says which states form the machine for a* and which for (ab)*, and glosses (ab)* as "the string ab repeated any number of times: ε, ab, abab and so on".

A14. Lesson 3 (tc3): the sentence now shows where the factor of m goes. Lesson 2's O(|w| · |Q|²) allowed every state to have moves to every other state; a `thompson` NFA has at most two moves out of each state, so O(m) transitions in all, and a simulation step costs O(m). Checked by running `thompson` on 3,000 random patterns: the largest out-degree was 2 and there were at most 4 states and 3.8 transitions per pattern character.

A15. Lesson 3 sidebar: "load balancer" and "health check" are now explained in two sentences (a machine that shares requests among the servers, tests each by requesting a page, and stops sending traffic to one that doesn't answer in time), so the reader can see why a slow home page took every server out.

A16. Lesson 5 (tc5): PEG is now expanded as "parsing expression grammar" with its one difference from the lesson's grammars (alternatives are tried in order and the first match is taken). Lesson 6 (tc6): LL and LR are now explained (both read Left to right; LL builds a Leftmost derivation top-down as Lesson 5's recursive descent does, LR builds a Rightmost derivation in reverse, bottom-up).

A17. The item is right, but the prompt of `expr_eval` is in `data/cs320-code.js`, which I was told not to edit. The reference solution lets Python's `ZeroDivisionError` through and no test divides by zero; the exact sentence to add to the prompt is given in my final message. Not changed by me.

A18. Lesson 7 sidebar (tc7): a sentence now states what the Entscheidungsproblem asked (a mechanical procedure that takes any statement of formal logic and decides whether it can be proved) and that Turing showed there is none, so the core lesson no longer depends on the optional one.

A19. Lesson 8 (tc8): EXPTIME is now written out as TIME(2ⁿ) ∪ TIME(2^(n²)) ∪ TIME(2^(n³)) ∪ ⋯, with a remark that the exponent of 2 is itself a power of n, parallel to how P was written.

A20. Lesson 8: the reduction's first bullet now says "pick one true literal from each clause (any one, if a clause has several)". Practice 4 now asks what independent set the proof builds and says any true literal will do; its answer gives both {x₁, ¬x₂} and {¬x₃, ¬x₂}.

A21. hilbert (optional): "sound" is now defined where it is first used (every statement the system proves is true), with its relation to consistency (sound implies consistent, not the reverse), and added to the key terms. The sketch of Gödel's argument is spelled out with it, a sentence notes that Rosser (1936) showed consistency alone is enough, and the later "sound and complete" paragraph repeats the meaning and says what soundness contributes to the reduction.

A22. Lesson 8's opening no longer leans on MATH 120's optional lesson: it states Turing's 1936 result directly and mentions the optional lesson only as an aside ("nothing here depends on it"). In the Hilbert lesson the two references now carry their own content (Boole's algebra of logic of 1854; a proof assistant is a program that checks proofs written in a formal system) and name the MATH 120 lessons only as pointers. The CS 310 half of the item is not mine.

A23. Lesson 1 (tc1): the dead state's alternative name now reads "trap state; no relation to the traps of CS 310, where the word means an event that hands control to the operating system". The matching note in CS 310 is that course's to add.

A24. The three forward references are all in the optional lessons and are pointers only, as the student noted. Each now gives the course's title so the reader knows what it is: "CS 360, Programming Languages", "CS 410, Distributed Systems", "CS 450 (Formal Methods and Verification, an elective)". The CS 340 reference that blocked the student is in CS 310.

#### Fact-check of the optional lessons

Corrections made in `hilbert`:

- Old: Hilbert "gave a lecture in Paris listing 23 unsolved problems". New: he lectured on the problems, had time to present fewer than half, and the published version lists 23. Source: Wikipedia "David Hilbert" ("He presented fewer than half the problems at the Congress"); the listed SEP entry confirms the 23 and the 1900 congress.
- Old quotation: "determined in a finite number of operations". New: "determined by a finite number of operations". Source: the Newson translation of the address (mathcs.clarku.edu/~djoyce/hilbert/problems.html).
- Old: Hilbert's program asks for a proof that the system is consistent and complete. New: the program asks for a consistency proof; Hilbert assumed the standard systems were also complete. Source: sephilbert describes only the consistency proof as the program's demand; sepgodel section 5 says "Hilbert (1928) ... had assumed that Peano Arithmetic and other standard theories were complete".
- Old: Ackermann was "his student" in 1928. New: "his former student" (doctorate under Hilbert, 1925; Wikipedia).
- Old: "his home city of Königsberg". New: "Königsberg, the city where he grew up" (his birthplace is given as Königsberg or nearby Wehlau).
- Old: Gödel's result "ended the program". New: it showed "that the program could not be carried out as Hilbert had stated it" (sephilbert: "generally taken to show that Hilbert's Program cannot be carried out", with revised programs continuing).
- Old: "if the system is sound, the statement is true and unprovable", with "sound" undefined and the stated theorem assuming only consistency. New: sound defined, and a sentence that Rosser (1936) reduced the assumption to consistency (sepgodel sections 2.5 and 4.3).
- Old: "In 1936 he [Church] proposed ..."; Turing "knew nothing of Church's work until his own was nearly finished". New: Church announced the proposal in 1935 and his papers appeared in 1936, a few months before Turing's; Turing learned of Church's work while his paper was being prepared for publication, then proved the two notions equivalent. Source: sepchurchturing.
- Old: Post was "a teacher at the City College of New York"; summary said "three independent answers". New: "of the City College of New York", "three answers", and a sentence that Post's paper gives a definition only and proves nothing about the Entscheidungsproblem (sepchurchturing: independent of Turing, submitted about five months later, no unsolvability result). "Soon proved equivalent" became "turned out to be equivalent".

Checked and found correct in `hilbert`: the tenth problem's content; Russell's paradox (1901); the program dating from the 1920s (1921); Hilbert and Ackermann's 1928 Entscheidungsproblem as a question about provability; Hilbert's Königsberg address on 8 September 1930 and its closing words; Gödel's announcement there the day before (7 September 1930), his age (24), publication in 1931, and both theorems as stated; Gödel's doubt about Church's proposal and acceptance of Turing's analysis; Post's "worker" and boxes; Davis, Putnam and Robinson from the 1950s and their 1961 exponential result; Matiyasevich in 1970 at 22, in Leningrad, using Fibonacci numbers; the joint Robinson and Matiyasevich papers; Hilbert's death in 1943 and his gravestone; the references to Lessons 7 and 8 (decider, encoding ⟨M⟩, Church–Turing thesis, halting problem, reductions); the four quiz answers. The Lesson 7 sidebar (Turing aged 23, published 1936–37, Church slightly earlier, equivalence proof) also checks out.

Not verified against a source I could open: that Robinson and Matiyasevich worked "by post" (the listed memoir, matiyasevich92, is behind a paywall; the joint papers themselves are confirmed), and the primary papers church36 and turing36 were checked through the SEP entry, not directly. Left as written.

Corrections made in `codelaw`:

- Old (summary): "a 2016 theft of about 50 million dollars". New: "the loss in 2016 of ether worth about 50 million dollars". Whether it was theft is the lesson's own first discussion question.
- Old: "In April 2016 a group of developers published ... It was an investment fund with no managers." New: published at the end of April 2016 by developers at a German start-up, Slock.it, and "presented as" a fund with no managers; a sentence in section 4 adds the SEC's finding that investors relied on Slock.it, its founders and the curators it chose. Source: secdao17 (deployed about 29 April; offering 30 April to 28 May 2016).
- Old: "Within a month about 11,000 people had sent it ether worth roughly 150 million dollars". New: "In the four weeks it was open to investors, more than 11,000 people sent it about 12 million ether, worth roughly 150 million dollars". Source: secdao17 (about 12 million ETH, about $150 million); the investor count and the "close to a seventh of all ether" (nearly 14%) are confirmed only by Wikipedia's "The DAO", not by a listed source.
- Old: the drained ether was "nearly a third of the fund", frozen "for several weeks". New: "about a third", "for about four weeks". Source: secdao17 ("approximately 3.6 million ETH, 1/3 of the total", held for 27 days).
- Old quotation: the letter said the ether had been claimed "legally and rightfully". That wording is not in the letter. New: the writer called it their "legitimate and rightful ether" and said taking it back by a fork would be seizure. Source: the letter's text as reproduced in press coverage of 18 and 19 June 2016 (found by search; no listed source carries it).
- Old: "The only way to return the money". New: "The only sure way to return all of the money".
- Old: in November 2017 a user "accidentally" froze about 514,000 ether in a Parity wallet contract and a rescue proposal "was rejected". New: the user said it was an accident; 587 wallets; the 2018 proposal "was not adopted and was withdrawn". Sources: EIP-999 (status Withdrawn) and press reports giving 513,774.16 ETH in 587 wallets. No listed source covers this paragraph (atzei17 predates it); see the source entry I propose.
- Old: discussion question 2 said the community "declined to reverse the Parity freeze in 2017". New: "the Parity freeze of 2017" (the decision came in 2018).
- Rice's theorem. Old: introduced as a new theorem "like those in Lesson 8" and applied to contracts without qualification, with tools that "escape the theorem by being allowed to be wrong in one direction". New: it is cited as the theorem Lesson 8 proved; a new paragraph says that strictly it concerns programs with unbounded time and memory, that gas and finite storage make the contract question decidable in principle but far beyond exhaustive search, and that tools approximate, some by over-reporting and some by searching for attacks and possibly missing one. The key term and the last quiz explanation were reworded to match (the quiz's correct option already said "false alarms or miss flaws").

Checked and found correct in `codelaw`: The DAO's terms as paraphrased (the "Explanation of Terms and Disclaimer" text, as reproduced in a Bitcoin Magazine legal analysis of June 2016: the code "controls and sets forth all terms", descriptions "merely offered for educational purposes"); the attack on 17 June 2016 and about 3.6 million ether; about 50 million dollars (Wikipedia; press reports range from 50 to 60 million); warnings published before the attack; the hard fork on 20 July 2016 at block 1,920,000 moving the ether to a withdrawal contract (ethfork16); Ethereum Classic and the SEC report of 25 July 2017 finding the tokens were securities (secdao17); gas semantics (ethgas: sender sets a limit, an out-of-gas run is reverted and the fee is kept, and gas exists so that the network "cannot get stuck in infinite computational loops"); the reference to Lesson 8 (halting problem, reductions, Rice's theorem and approximating tools are all there) and to CS 100 Lesson 3 (ACM Code); the four quiz answers.

Not verified against a source I could open: szabo97 (the First Monday server returned an error; the SEC report's footnote confirms Szabo as the originator of "smart contract" in the 1990s, but the vending-machine example was not rechecked), lessig06 (book, not fetched), rice53 and atzei17 (library access). These claims are standard and were left as written.

### CS 340 Databases

- **B1.** db1 now says outright that from here on "relation" means the named-attribute version (the product definition is its origin, with a column order chosen), and the key term "Relation" was rewritten to match.
- **B2.** db2 states the rule where PRIMARY KEY is introduced: a primary-key column may never be NULL (standard SQL makes PRIMARY KEY imply NOT NULL), and explains that SQLite enforces this only for INTEGER PRIMARY KEY columns and STRICT tables, which is why `enrolled` writes NOT NULL on its key columns. Checked in SQLite 3.53.
- **B3.** db2's quirks section now says what a PRAGMA is: SQLite's own, non-standard statement for reading or changing a setting of the database or connection.
- **B4.** db3's introduction now says that `REFERENCES students` with no column refers to that table's primary key and means the same as Lesson 2's `REFERENCES students(sid)`, and that the script drops some of Lesson 2's NOT NULL and CHECK constraints for brevity.
- **B5.** db3 explains `ROUND(x, 1)` directly after the GROUP BY example that first uses it.
- **B6.** db3 explains `SELECT 1` after the EXISTS example: EXISTS only asks whether any row comes back, so the inner query conventionally selects the constant 1.
- **B7.** db3 explains that the grouping is on `s.sid` so that two students with the same name stay separate, and that `s.name` is listed only because of the SELECT rule.
- **B8.** db3 explains that `(cid)` after a CTE's name names its column, and why it is needed here (the SELECTs produce a column called `needs`).
- **B9.** db3 now defines transitive closure in full as a new term: it restates transitivity, shows that "needs" is not transitive (CS340 needs CS240, CS240 needs CS102, but there is no row (CS340, CS102)), and describes the closure as adding every such missing pair until none is missing.
- **B10.** db4's BCNF decomposition section now says, before the formulas, that a table's name also stands for its set of attributes, and what R₁ ∩ R₂ and R − Y then mean.
- **B11.** db4 gives the reason for the shortcut (in a closure computation the first given FD that fires has its left side inside X, so X contains a superkey) and limits it to tables whose given FDs all lie within them; the "One subtlety" paragraph now says explicitly that this does not contradict the shortcut, because a piece produced by a split has no FD list of its own.
- **B12.** db4 now connects the two sentences: with Y = R₁ − X, joining t's R₁ part with u's R₂ part produces exactly the row the definition of X ↠ Y requires, so "the join adds nothing" and "X ↠ R₁ − X" are the same condition.
- **B13.** db4 explains both ways an MVD is trivial (holds in every table): if Y ⊆ X the required row is u itself, and if X ∪ Y is all of R the required row is t itself.
- **B14.** db4 now checks "every FD is an MVD" against the definition: t and u agree on Y, so the row with t's Y values and u's other values is u.
- **B15.** db4 names the method (3NF synthesis), gives its three steps, shows that on the street/city/zip example it returns the original table, and says the course states the guarantee without proof and sets no problems on it.
- **B16.** The hints of `fd_keys` and `bcnf_decompose` (data/cs340-code.js) now say what `itertools.combinations(items, k)` produces, with an example.
- **B17.** db5's note on pages now says it gives all the lesson needs and that CS 310 is this term's operating systems course, with nothing here depending on it.
- **B18.** db5's B+ tree definition now separates the two letters: a node holds n keys and n + 1 children, and m is the tree's fixed maximum for n.
- **B19.** db5 explains two-thirds: half full is only the guaranteed minimum, a node is half full just after a split and then fills up, and for random insertions the average is about 69% (ln 2); two-thirds of 256 is about 170.
- **B20.** db5 now explains the INSERT with a column list and that SQLite fills an omitted INTEGER PRIMARY KEY with the next unused integer, so the ids are 1 to 100,000 (checked by running it).
- **B21.** db5 explains `fetchone()` next to that code: the first row only, as a tuple.
- **B22.** db5 explains how the temporary B-tree sorts: rows are inserted keyed on the sort column, a search tree keeps keys in order, and reading it left to right gives the sorted rows.
- **B23.** db5 has a new paragraph on LIKE and indexes (a prefix pattern matches one stretch of the sorted order and can be a range search; a pattern starting with % cannot use an index), with SQLite's case-sensitivity caveat, verified with EXPLAIN QUERY PLAN. P3(c) can now be answered from the notes.
- **B24.** db5 P2(b) now says the index's leaves hold rids and the row itself is in the heap file, which is what the answer's "2 index pages plus 1 data page" assumes.
- **B25.** db6 adds the derivation: each merge pass divides the number of runs by M − 1, so k passes suffice once (M − 1)ᵏ ≥ ⌈B/M⌉, and the 1 is pass 0.
- **B26.** db6 replaces the unsupported sentence with a calculation: 2⁴⁰ bytes in 8 KB pages is 134,217,728 pages, 1 GB is 131,072 pages, pass 0 makes 1,024 runs, one merge pass finishes, so two passes.
- **B27.** db6's Grace hash join bullet now says why M − 1: one page of memory reads the input and each of the other M − 1 collects one piece.
- **B28.** db6's join-size bullet now argues both cases, counting from whichever side has fewer distinct values, so the case where V(R, a) is the larger is shown.
- **B29.** The student is right. db6's code now computes `v_sid = min(10_000, step1)` and passes it, and the text says the cap also applies to a join's result; the output is unchanged (5000.0 5000.0, rerun).
- **B30.** db6's SQLite section is now runnable Python that continues Lesson 5's code: it drops `idx_city_age` (so the state is stated), creates and fills `cities`, shows the automatic-index plan, then recreates the index and shows the plan that uses it. All outputs were produced by running it.
- **B31.** db6 now runs `ANALYZE` in that same block, prints `sqlite_stat1`, and explains the numbers (100000 20000 274); the earlier mention points to it.
- **B32.** db6 P4 gets a hint saying that the notes give no formula, what "avoids a product" means for an order, and how to organize the listing.
- **B33.** The `join_order` hint (data/cs340-code.js) now explains frozenset (and why a plain set won't do as a dict key), bitmasks in one clause, and `itertools.combinations`.
- **B34.** db2 has a new short section, "Changing and deleting rows", introducing UPDATE and DELETE with a run example that rolls itself back so later outputs are unchanged; db7 points back to it.
- **B35.** db7 adds a second example with BEGIN and ROLLBACK written out as SQL statements, with outputs from running it, and says what COMMIT would have done.
- **B36.** db7 glosses NP-complete in one sentence and points to CS 320 Lesson 8, this term, for the definition.
- **B37.** db7's 2PL argument is now spelled out with lock points: every conflict edge goes from an earlier lock point to a later one, so a cycle would put a transaction's lock point before itself.
- **B38.** db7 now says CS 310 Lesson 5 is in this term's operating systems course and that nothing here depends on it; the wait-for graph is fully defined in the lesson itself.
- **B39.** db7 now says where the lost update falls: possible at READ COMMITTED (exactly the "release S locks after each read" case), prevented at REPEATABLE READ with locks, where it becomes the deadlock.
- **B40.** db7 P4 now asks which of the lesson's anomalies describe the scenario and says more than one does; the answer explains why both phantom and write skew fit.
- **B41.** The `lock_manager` prompt (data/cs340-code.js) now says an upgrade by the only holder is granted even when other requests are queued, and that otherwise it joins the back of the queue. This matches the reference solution and tests, which are unchanged.
- **B42.** db8 defines a dirty page where the word first appears and says it is unrelated to Lesson 7's dirty read.
- **B43.** db8 now says what a file-system journal is before comparing it, and that CS 310 is this term's operating systems course.
- **B44.** db8's CLR paragraph is reordered: it says up front that the notes' `recover` is simplified and correct only for logs in which no loser has a CLR, then gives the A, B, C example of what goes wrong, then points to the programming problem that writes the full version.
- **B45.** db8 quiz Q3 is reworded in plain words (T1's update of X from 5 to 8, T1's commit record, T2's update of X from 8 to 3), with no new notation.
- **B46.** db8 gives two-phase commit one sentence of explanation, says it is unrelated to two-phase locking, and marks it as a preview of the Year 4 course CS 410.
- **B47.** db8 now says how the reader picks the latest answer: each copy carries a version (timestamp or counter) set by the write, and the reader takes the newest.
- **B48.** The `kv_store` hint (data/cs340-code.js) now shows how to truncate: open with "r+b" and call `f.truncate(n)`.
- **B49.** The `kv_store` prompt now says what Bitcask is (a storage engine built for the Riak database) before describing its design.
- **B50.** blacklist section 3 now introduces "gang nominals" as the police's name for people on the Matrix, before section 4 uses it.
- **B51.** blacklist now says the second schema assumes an existing table `people` with primary key `person_id`.
- **B87.** The three CS 310 citations in db5, db7 and db8 now each say that CS 310 is this term's operating systems course and that the lesson does not depend on it; each already had, or now has, a self-contained gloss.
- **B88.** db8's "a later course on distributed systems" now names CS 410 in Year 4 and says the mention is only a preview.
- **B89.** `itertools.combinations`, `heapq` and frozensets/bitmasks are now explained in the hints that name them (`fd_keys`, `bcnf_decompose`, `join_order`, `conflict_serializable`).
- **B90.** No change in CS 340: its optional lesson defines provenance where it uses it, and a core or elective lesson may not depend on an optional one. If anything is wanted, it is a one-clause gloss in CS 350's gr6 sidebar.
- **B91.** Both blocking parts are resolved (B23 and B48).

#### Fact-check of the optional lessons

Corrections made in `txhist`:

- Old: SABRE "was in full service by the end of 1964" with "travel agents' terminals" connected to "a pair of IBM computers". New: in service in the early 1960s, 7,500 reservations an hour by the mid-1960s, terminals in the airline's own reservation offices on more than 10,000 miles of telephone lines to a processing center in New York; travel agents from 1976. Source: IBM Heritage "Sabre" (ibmsabre), which gives none of the old details and dates travel agents to 1976.
- Old: a hand booking "took a long time". New: about 90 minutes on average. Source: ibmsabre.
- Old: Gray's 1981 paper was "for a general audience", "begins" with clay tablets in Sumer and bound ledgers, and defined consistency as obeying "the rules of the business". New: a conference paper (VLDB) written at Tandem, which begins with contract law and the wedding ceremony, defines consistency as obeying "legal protocols", and discusses bookkeeping (clay tablets or paper and ink, never altering the books, compensating entries) in a later section. Source: the paper itself (gray81), read in full. The Sumer opening belongs to Gray and Reuter's 1993 textbook, not this paper.
- Old: "As Lesson 7 warned, the letters are not equally sharp." Lesson 7 gives no such warning; it only says that rules the database doesn't know are the application's job. Reworded to cite Lesson 7 for exactly that.
- Old: Gray "circulated a proposal among two dozen colleagues across the industry". New: written with about two dozen people from companies and universities; a condensed version appeared in Datamation on 1 April 1985. Source: anon85 (its own introduction and author list).
- Old: "A typical large system of 1985 managed a few dozen to a few hundred" transactions per second. New: the paper's table runs from 1 to 400, with 15 labelled "common" and 50 "good". Source: anon85.
- Old: the benchmark required "all four" ACID properties "or its number didn't count". The paper never uses the word; it requires fine-granularity locking and logging and a duplexed log, and 95% of responses within one second. Rewritten to say that, with the later TPC benchmarks credited for explicit ACID tests; discussion question 3 reworded to match. Source: anon85.
- Old: the anonymous byline "was his idea, so that it would belong to the whole industry". Not supported by any listed source; replaced by what the paper shows (no single author named, all contributors listed on the last page).

Corrections made in `blacklist`:

- Old: "From about 2013 ... the tax authority's rules became severe." New: the law was strict from the start and enforcement hardened after the 2013 fraud case, which is what the parliamentary report describes.
- Old: "in more than a thousand of the affected families children were taken into care". The published counts are of children, not families. New: "well over a thousand children of affected families".
- Old: "More than 25,000 families were at first recognized as victims ... has since grown to several tens of thousands." New: at least 30,000 euros was promised to every wrongly accused parent before the resignation; by January 2024, 33,335 people had been recognized, about half of almost 70,000 who came forward. Source: DutchNews, 22 January 2024 (not yet in CSA.sources).
- Old: the 3.7 million euro fine was "its largest fine for a government body". New: the largest fine the regulator had ever imposed at the time, April 2022. Source: NL Times, 12 April 2022, quoting the AP.
- Old: "Thousands of employees could look at the list" and "Information from it was passed to other organizations." I could not confirm either from a page I could open. Replaced by the regulator's finding that access was poorly secured; the sharing sentence is removed. "Medical details from tax returns" became "a deduction for high medical costs", and "debt relief" was added to the consequences. Source: NL Times report of the AP decision.
- Old: Amnesty "about 40% had no record of involvement in any violent offence", and people added "because of who their friends or relatives were". I could not confirm the 40% figure. New: 3,806 people in October 2017, 78% Black against 27% of those responsible for serious youth violence, 64% rated green, people listed who had never been involved in violent crime, inclusion for online associations and shared music videos; launch year 2012 added. Sources: Amnesty UK (amnesty18matrix) and the Guardian's report of it.
- Old: the regulator found "green-rated people were treated much like red", "no clear rule for getting off the list", and a council's leaked copy "reached gang members themselves". None of these could be confirmed. New: the ICO's November 2018 enforcement notice, sharing with councils, housing associations and education authorities (with the ICO's own sentence quoted), victims not always distinguished from offenders, informal lists of removed people, and the ICO's investigation of a London council's data breach. Source: ICO statement of 16 November 2018.
- Old: "The police later removed more than a thousand names, and in 2024 they stopped using the Matrix." New: after a legal challenge in 2022 they agreed to remove more than a thousand names (over 1,100), and the Matrix was decommissioned in February 2024 over concerns about disproportionality. Sources: Metropolitan Police announcement and press coverage, February 2024.

Checked and found correct: the 1953 meeting on a flight (ibmsabre); the Eswaran, Gray, Lorie and Traiger paper and its date; the title, venue and year of Gray's 1981 paper and its three properties; the DebitCredit transaction, the tps and cost metrics, and the Datamation date (anon85); ARIES having five authors and appearing in 1992; the 17 December 2020 date and title of the parliamentary report; the 2.75 million euro fine in 2021 and the 3.7 million euro fine for FSV; roughly 270,000 people on the FSV and its shutdown in February 2020; refusal of payment arrangements; Gray's disappearance on 28 January 2007 on the way to the Farallon Islands to scatter his mother's ashes, the Coast Guard search and the volunteers examining imagery; the lessons' references to Lessons 1, 3, 4, 7 and 8 and to CS 100 Lesson 3; all eight quiz answers.

Could not open, and left as written because they are well established: Härder and Reuter coining ACID in 1983 (DOI page), Gray's 1998 Turing Award (ACM page returned 403), the Dutch regulator's own pages (403) for the 1.4 million dual nationalities and the nationality indicator in the risk model, the Venice Commission page for the report's wording on the rule of law, the TPC's founding in 1988, Gray's 1985 Tandem report, and IMS's origin in the Apollo programme. The `apfsv22` URL now opens a general news listing instead of the press release.

### CS 350 Computer Graphics (an elective)

B52. Lesson 1 (gamma): added why the formula's 2.4 comes out close to a plain power of 2.2 (the +0.055 and ÷1.055 offset the higher exponent), with the values at c = 0.5: sRGB 0.2140, 0.5^2.2 = 0.2176, 0.5^2.4 = 0.1895. The key term's "roughly 1/2.2" now agrees with the text.

B53. Lesson 1 (alpha compositing): added a derivation of both premultiplied formulas from "opacity = fraction of the pixel covered" (the background shows through the remaining 1 − α_F and covers α_B of that), and a worked example, 50% red over 50% blue giving C_p = (0.5, 0, 0.25), α_C = 0.75.

B54. Lesson 1 (Bresenham): "octant" is now defined where it is first used, as one of the eight 45° wedges that the axes and the diagonals cut the directions into.

B55. Lesson 1 (Bresenham): replaced "passes beyond the midpoint" with a statement in terms of y and the screen (the line crosses the column at a larger y, lower on the screen, nearer row y + 1), and tied the opposite case, F(M) ≤ 0, to the figure's x = 1 example.

B56. Lesson 2: shear is now defined at its first mention with a 2D example matrix [1 k; 0 1], and the homogeneous-coordinates paragraph says exactly how the 3 × 3 translation matrix is a shear of 3D space (each plane slides by (t_x, t_y) times its height z).

B57. Lesson 2: removed "interpolate" from the quaternion remark; it now says they make it easy to compute the in-between orientations of a smooth turn.

B58. Lesson 2 (transforming normals): wrote out a · (b × c) in full, listed its six signed products, and expanded (a × b) · c to show the same six; checked numerically.

B59. Lesson 2 (transforming normals): added a paragraph on the sign of det A, with the reflection A = diag(−1, 1, 1) worked through (B alone sends (1, 0, 0) to (1, 0, 0), dividing by det A = −1 gives the correct (−1, 0, 0)), so the `transform3d` hint no longer introduces anything new. The hint itself (in data/cs350-code.js) is unchanged.

B60. OpenGL is glossed at its first use in Lesson 3 (a programming interface for sending drawing commands to graphics hardware), Direct3D in Lesson 4 (Microsoft's counterpart), and in Lesson 5 "fixed-function pipeline" is explained (one built-in lighting formula a program could only switch on and set constants for). None of this depends on the optional history lesson.

B61. Lesson 3: the view matrix's first row is now written out as four entries (u_x, u_y, u_z, −u · e), with the product with (p, 1) shown to be u · (p − e), before the short notation is used.

B62. Lesson 3: added a sentence before the perspective matrix separating the three letters: f (field-of-view scale), f_ar (far distance) and n (here the near distance, not a normal).

B63. Lesson 3: added the rearrangement z_ndc = (Az + B)/(−z) = −A − B/z with −A = (f_ar + n)/(f_ar − n) and −B/z = 2 f_ar n/((f_ar − n)z), stated to be the expression in the code; this is also the form Lesson 4 quotes. Checked numerically that all three forms agree.

B64. Lesson 3 (clipping): added how the cut is done (one plane at a time, inside test such as x ≥ −w, new vertices by linear interpolation where an edge crosses) and how the resulting polygon is split into a fan of triangles for the rasterizer; the parenthesis now says plainly that the graded problems don't clip.

B65. Lesson 3: shadow maps are glossed where mentioned (a picture of the scene's depths drawn from a light's position, used to find which surfaces the light reaches).

B66. Lesson 3, practice problem 1: the question now says what a pinhole camera is and that its image plane is behind the hole but the same similar triangles apply; the answer names the two similar triangles.

B67. Lesson 4 (edge functions): added the reason all three edge functions are positive inside, using the walking picture (the interior stays on your right along all three edges).

B68. Lesson 4 (barycentric coordinates): the text now says the weights sum to 1 for every point, explains why outside (signed areas; the p terms cancel in the sum, leaving E(a, b, c)), and gives an outside example, (9, 1): −3 + 40 − 8 = 29. The quiz explanation was reworded to match "any point".

B69. Lesson 4 (fill rules): rewrote the gradient paragraph. It gives g_x and g_y separately as per-pixel rates, names the pair as MATH 131's gradient, and spells out the step from g_x > 0 to "left edge" and from g_x = 0, g_y > 0 to "top edge".

B70. Lesson 4 (perspective-correct interpolation): added a short derivation of why q/w and 1/w are linear on the screen (q = αx + βy + γz on the triangle's plane; dividing by w leaves a linear expression in the screen coordinates x/w and y/w).

B71. Lesson 4 (back-face culling): added that Lesson 3's y flip only renumbers rows and does not mirror the picture, so a front face still looks counterclockwise; the flip is counted once, in the sign of E computed from pixel coordinates.

B72. Lesson 5: the exponent in the Taylor argument is now s throughout (cos^s θ ≈ e^(−sθ²/2)), so n is only ever the normal; the numeric example says s = 100, θ = 0.1 radians.

B73. Lesson 5: the out-of-plane example is now computed in the text with explicit vectors: r · v = cos² 30° = 0.75 (41.4°) and n · h = 1.732/1.871 = 0.926 (22.2°), with the 10° case stated as the same steps (14.11° and 7.11°). Recomputed.

B74. Lesson 5: "It is the model in OpenGL's original fixed-function pipeline" became its own paragraph beginning "Blinn–Phong is the model that early versions of OpenGL ... had built in".

B75. The student's arithmetic is right. Lesson 5's example now gives the number, 0.1853⁴ ≈ 0.0012 against Phong's 0.0008, and says the four-times rule is a small-angle approximation that 36.9° does not satisfy, instead of claiming the two are "close".

B76. Lesson 5 (example): the encoding step is shown: 1.055 × 0.8127^(1/2.4) − 0.055 = 0.9127, × 255 = 232.7 → 233, and likewise 0.2727 → 143.

B77. Lesson 5 (aliasing): added the sample values for the 1.5-pixel stripes (positions 0.5, 0, 1.0, 0.5, 0, 1.0 within a cycle; dark, dark, light, repeating) and why the false period is 3 (each pixel advances 2/3 of a cycle, so the samples realign after 3 pixels = 2 cycles).

B78. Lesson 5 (aliasing): added the reason for "twice": a cycle is one dark and one light stripe and each needs at least one sample.

B79. Lesson 5 ("Why it matters"): "physically based" and "energy conservation" are glossed in the sentence (fitted to measurements of real materials; a surface never reflects more light than it receives).

B80. Lesson 6 (reflection): added that R = d − 2(d · N)N is Lesson 5's r = 2(n · l)n − l with l = −d, because l points away from the surface and d toward it.

B81. Lesson 6 (ray–plane): replaced the one-line remark with the 3D inside test: E(a, b, p) = n · ((b − a) × (p − a)) with n the triangle's normal, weights formed as in Lesson 4, and a worked example (weights 5/12, 1/4, 1/3). Checked.

B82. Lesson 6 (camera rays): explained that x, y and −1 are components along the camera's axes, and added an example with Lesson 3's camera: the centre ray is −w = (−0.667, −0.333, −0.667), straight at the target.

B83. Lesson 6 (shading): the parenthesis became a paragraph saying when N · d > 0 happens (a ray hitting a sphere from inside, or a plane from behind) and why the normal is flipped (Lesson 5's model needs n on the viewer's side, and the ε offset would otherwise go to the wrong side).

B84. Lesson 6 (acceleration): added how a BVH is built (box, sort along the longest side, split in half, repeat) and why a ray usually follows about one path down (it normally misses one of the two child boxes, though it may have to search both).

B85. Lesson 6 (GPUs): the sentence now says where the noise comes from (a few rays per pixel in random directions give neighbouring pixels different answers), names denoisers, and points to the rendering-equation section for how the noise shrinks.

B86. Correct: aliasing is taught in Lesson 5. The filmgpu lesson now says "the aliasing of Lesson 5", with a link.

B88. CS 350's two forward references are now marked as such: whosees says "machine learning (the subject of CS 370, next term)", and filmgpu says the 2012 network was AlexNet, "which CS 100 Lesson 1 mentioned; a Year 4 course, CS 470, tells the story in full". Neither is needed for anything in the lesson.

B89. No change needed in CS 350: `matmul` is defined in full where Lesson 2 uses it, as the item itself notes. The other tools named are CS 340's.

B90. The gr6 sidebar now defines provenance in place (a trustworthy record of where something came from and what has been done to it). I did not add a pointer to CS 340's optional lesson, since an elective's sidebar should not lean on another course's optional lesson; the two uses are consistent.

B91. Noted; nothing in CS 350 was reported as blocking.

(B87 concerns CS 340 only.)

#### Fact-check of the optional lessons

Corrections made:

- filmgpu: "Jagged edges (Lesson 4's aliasing)" → "the aliasing of Lesson 5" (linked). Checked against the core lessons.
- filmgpu: "In 1981 Jim Clark ... designed a chip" → "Around 1980 Jim Clark ... designed with his students a chip ..., which he described in a paper in 1982"; key term changed to match. Sources differ on the design date (1979 to 1981); the paper is clark82 (SIGGRAPH 1982).
- filmgpu: "Clark founded Silicon Graphics in 1982" → "at the end of 1981". Wikipedia and the SIGGRAPH 1984 award biography give November 1981; 1982 is when he left Stanford for it.
- filmgpu: "an average of several hours per frame" → "about 7 hours per frame; single frames took from 2 to 13 hours", and the figures are now attributed to the 1995 Pixar/Sun announcement. That announcement (Business Wire, 30 Nov 1995, as archived on a mailing list) gives 114,000 frames, 117 Sun SPARCstation 20s, 800,000 computer hours, 2 to 13 hours a frame. 800,000/114,000 = 7.0.
- filmgpu: "A film at higher resolution needs about 130,000 frames" → "A 90-minute film, at 24 frames a second, has about 130,000 frames, each with several times as many pixels" (90 × 60 × 24 = 129,600).
- filmgpu: "the Reyes paper says so directly: the authors chose to fake reflections" → "lists keeping ray tracing to a minimum among its design goals: the authors approximated reflections with texture maps wherever they could" (the paper's "minimal ray tracing" goal; from memory of cook87, which I could not open). "Film set the group three requirements" → "requirements ... Three of them mattered most", since the paper lists more than three goals.
- whosees: "which CS 100's optional lesson cited" → "which CS 100 Lesson 5 described" (Gender Shades is in the core lesson "AI in society"). "as high as 35%" → "as high as 34.7%" (gendershades abstract: up to 34.7% for darker-skinned females, at most 0.8% for lighter-skinned males, 3 systems).
- whosees: "two colleagues in a computer shop ... a new webcam's" → "two colleagues at the shop where they worked ... an HP computer's webcam"; HP's explanation now reads "might do poorly when the face was not well lit from the front". News reports (CNN, CBS, IBTimes, Dec 2009) say a retail store, not a computer shop, and quote HP on "insufficient foreground lighting".
- whosees: "For dark skin, the shine of light reflected at the surface matters much more" → "darker and older skin, Kim has written, needs much less of it to look lifelike, and depends more on other things". Neither kim21 nor Kim's 2020 Scientific American article, as far as I could read them, says "shine"; the article says translucency dominates only "young, white skin" and that darker and older skin needs less. The quiz explanation was changed to match.
- whosees: "almost none the tightly coiled hair ... A studio that wanted to render a Black character well had to do its own research first" → the counts from kim21 (19 skin papers showing only white people; 41 hair papers showing only straight or wavy hair; two attempting afro-textured hair, for "over a billion" people), and "Anyone who wanted to render a Black character well had far less published research to build on". The studio sentence had no source.
- whosees: "doctors were asked ..." → "21 medical students" (borkin11, section 6.2: twenty-one Harvard Medical School students). "a color map whose brightness changed steadily" → "a simpler map running from red through white to black" (the paper's diverging red/black map), and the result is now given as the paper states it: about 47% more low-stress regions found in the 2D view and about 82% more in 3D. The per-condition accuracy percentages often quoted (39%, 62%, 71%, 91%) are only in the paper's Figure 7, which I could not read as text, so the lesson does not quote them.
- whosees: color vision deficiency "About 1 man in 12 and 1 woman in 200" now carries the qualifier that these are the usual figures for people of northern European descent and that most other populations are somewhat lower. None of the lesson's sources states the prevalence.
- whosees: Shirley cards. "a Kodak employee named Shirley" → "Shirley Page"; "improved ... in the 1970s and 1980s" → "by the 1980s"; "Shirley cards showing women of several skin colors in the 1990s" → "a Shirley card showing three women with different skin colors in the mid-1990s" (NPR 2014 and 99% Invisible, both drawing on Roth: cards from the 1950s, labelled "normal", film adjusted by the 1980s, multiracial card 1995).

Checked and found correct: Whitted's 74 minutes, 480 by 640 pixels, VAX-11/780 (whitted80, Table 1: Fig. 6, the refraction picture, 74 min); Reyes paper 1987 by Cook, Carpenter and Catmull; Toy Story's 114,000 frames, 117 computers, 800,000 machine-hours (see above); the 2019 Turing Award to Catmull and Hanrahan; WCAG relative luminance coefficients, the contrast ratio (L1 + 0.05)/(L2 + 0.05), its range 1 to 21, 4.5:1 for ordinary text and "color is not used as the only visual means" (wcag22); the worked example recomputed (128 → 0.2159, Y = 0.1544, ratio 1.285, which the lesson gives as about 1.28); Gender Shades figures; the kim21 authors and its claims about translucency and hair; the furniture and chocolate makers (99% Invisible, from Roth); Matplotlib's description of jet and of perceptually uniform maps (mplcolormaps); the lesson's references to core Lessons 1, 2, 3, 4, 5 and 6 and the Lesson 5 sidebar; all eight quiz answers.

Could not verify against the listed sources, and left as written because I am confident of them from general knowledge: GeForce 256 (1999) and programmable shaders (2001); CUDA (2007); the 3dfx Voodoo (1996); OpenGL (1992); Star Trek II and Tron (1982); Tin Toy's Academy Award; Jobs buying the division in 1986; RenderMan's shading language by Hanrahan and Lawson (hanrahan90 was not reachable); Google's 2021 camera retuning and the ten-step Monk scale of 2022 (skintone.google returned no text); the Fitzpatrick scale's six steps (kim21 confirms its 1975 date and its purpose, UV damage); viridis's designers and Matplotlib 2.0 (2017) making it the default (the Matplotlib page cited does not say). ACM, IEEE, the Canadian Journal of Communication, Nature and amturing.acm.org refused automated access, so cook87, hanrahan90, clark82, roth09, crameri20 and turinglist were not read directly; Whitted's and Borkin's papers were read from university-hosted copies.

