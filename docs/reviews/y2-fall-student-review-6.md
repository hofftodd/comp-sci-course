# Student review: Year 2 Fall

*Round 6, the first to include the optional history and ethics lessons. Written by a student agent started with no context, using the prompt in `CLAUDE.md`. Saved unedited.*

I'm a second-year CS student. Before this term I completed CS 100, WRIT 100, CS 101 and CS 102 (Python programming, recursion, basic big-O, stacks, queues, linked lists and BSTs), MATH 120 and MATH 121 (discrete math: proofs, recurrences, counting, basic probability, expectation), MATH 130 and MATH 131 (single-variable calculus, series, some multivariable calculus and double integrals), and PHYS 150. I had never written C or assembly and had never used NumPy. I read all four course dumps in order (cs201, cs210, math220, math230), including the optional lessons, and tried every quiz and practice problem. Almost everything was explained before it was used. Below are the places where I actually got stuck or confused.

### CS 201 Data Structures

#### ds1: Asymptotic analysis

1. "The standard ladder: 1 < log n < n < n log n < n² < n³ < 2ⁿ < n!, each growing strictly slower than the next. (MATH 130's L'Hôpital lesson shows why powers beat logarithms and exponentials beat powers.)" The reason given covers every step except the last one. Nothing says why n! grows strictly faster than 2ⁿ, and L'Hôpital doesn't apply to n!.

#### ds7: Graphs: representation and traversal

2. "A path is a sequence of vertices, each joined to the next by an edge. A cycle is a path that returns to its start." In an undirected graph, A, B, A fits this definition: it goes along the edge {A, B} and back. That would make every graph with at least one edge contain a cycle. Nothing says whether a path may reuse an edge. This matters in ds8 P2 ("decide whether adding each edge … would create a cycle"), where that kind of back-and-forth obviously isn't meant to count.

#### ds8: Union-find, tries, and choosing a data structure

3. These two statements seem to contradict each other. In ds1 (pair_sum): "Checking x in s or adding to a set takes Θ(1) time on average, however large the set is." In ds8: "A hash set is also O(L) expected per lookup (hashing reads the whole string)." I couldn't tell which cost to use for a set of strings, for example in pairs_with_difference or when comparing a trie with a set. Was the earlier Θ(1) assuming keys of fixed size?

### CS 210 Computer Systems I

#### sy4: Pointers and memory

4. "malloc(n) reserves n bytes and returns a pointer to them (or NULL if it can't)." The lesson stresses that a pointer's type tells the compiler how many bytes to read and how to interpret them. But it never says what type of pointer malloc returns. The same call is assigned straight to an int * (`int *squares = malloc(n * sizeof(int));`) and to a char * (`char *out = malloc(strlen(s));` in P3), with no conversion shown. I didn't understand how one function's result can be both types.

#### sy5: Machine code and assembly

5. In the teaching_machine problem: "A line may start with one or more labels (loop:), and anything after # is a comment; blank lines are ignored." It doesn't say what to do with a line that holds only a label and no instruction, such as `done:` on its own line. Should the line be ignored, or should the label point to the next instruction? The notes' example always puts an instruction after the label (`done:   halt`), so I couldn't tell what the tests expect.

### MATH 220 Linear Algebra

#### la6: Orthogonality and least squares

6. "The vectors A**x** make up the column space, so the closest one to **b** is the projection of **b** onto the column space. The error **b** − A**x̂** must be orthogonal to every column of A." So far projection was only defined, and the "perpendicular point is the closest" argument only given, for a line through a single vector **a**. For a whole subspace, the lesson doesn't define projection, doesn't show that a point with the error orthogonal to every column exists, and doesn't show that it is the closest point. That is the step the normal equations rest on.

#### la8: The singular value decomposition and PCA

7. "The eigenvector with the largest eigenvalue is the first principal component, the direction of greatest spread; its eigenvalue is the variance of the data along it." Also, from pca2d: "the fraction of the total variance along it". Neither "variance of the data along a direction" nor "total variance" is defined. From the example (5.15/(5.15 + 0.15) ≈ 97%) I guessed that the fraction is λ₁/(λ₁ + λ₂). But I don't know why an eigenvalue equals the variance of the points projected onto that direction, or why the eigenvalues add up to the "total".

### MATH 230 Probability and Statistics for Computer Science

#### ps1: Bayes' rule in practice

8. "A second, independent positive test changes things: now the prior is 0.167, and the same calculation gives about 0.80." Also "Each independent piece of evidence multiplies the odds by its likelihood ratio." Two test results on the same person can't be independent in the ordinary sense of MATH 121, since both are more likely to be positive if the person has the disease. The naive Bayes section later says the words are independent "given the class". The test example never says that "independent" here means independent given disease status. So I wasn't sure what assumption the multiplication in P2 and in bayes_update actually relies on.

### Across courses

No other problems span courses. Each place where notation is reused, I was told. The three meanings of α (load factor in CS 201 Lesson 3, the inverse Ackermann function in CS 201 Lesson 8, the significance level in MATH 230 Lesson 7) are each flagged. So are the two meanings of "heap" (CS 201 vs CS 210 Lesson 4) and the two ways of counting tree height (CS 201 vs CS 102). The forward references (CS 201 to CS 210 Lessons 1 and 7, MATH 220 Lesson 8 to MATH 230 Lessons 4 and 6, MATH 230 Lesson 8 to MATH 220 Lessons 1 and 6) were consistent with what those lessons actually say.

## Professor's response

1. CS 201 ds1: the ladder item now proves the last step directly. For n ≥ 4, n!/2ⁿ = (1/2)(2/2)(3/2)(4/2)⋯(n/2) ≥ (3/4)(n/2), because every factor from 4/2 on is at least 1. That bound grows without limit. It holds with equality at n = 4 (24/16 = 1.5); I checked it in Python for n = 4 to 29.
2. CS 201 ds7: a path now never repeats a vertex. A cycle is a path of at least one edge plus one more edge back to the start, using no edge twice. In an undirected graph that takes at least three vertices, and the notes give A, B, A as an example of what is not a cycle. ds8 P2's answer ("already connected by a path; adding the edge closes it into a cycle") matches this definition.
3. CS 201: the root cause was in ds3, which stated Θ(1) expected without saying what counts as a step. ds3 now says the bound treats one hash and one key comparison as single steps, which is true for fixed-size keys such as numbers. Hashing or comparing a string of length L costs Θ(L), so string keys cost Θ(L) expected per operation, still independent of the table's size. ds8's trie comparison now cites this. The `pair_sum` prompt now says "for numbers (or any keys of fixed size)". `pairs_with_difference` uses integers, so Θ(1) applies there.
4. CS 210 sy4: the notes now say that `malloc` returns `void *`. That is a generic pointer, an address with no type, and it can't be dereferenced. C converts it automatically to any other pointer type on assignment, so the same call can go into an `int *` or a `char *`, and the variable's type decides how the bytes are read.
5. CS 210 `teaching_machine`: the prompt now says that a line holding only labels (such as `top:`) is allowed, and those labels name the next instruction. This is what the solution does, and an existing test ("jz and labels on their own line") already checks it. Problem checks pass.
6. MATH 220 la6: the least-squares paragraph now works for a whole subspace. It looks for x̂ whose error e = b − Ax̂ is orthogonal to every column. Expanding Ay as a combination of the columns shows that e is then orthogonal to the whole column space. The Pythagorean argument used for a line (b − Ax = e + A(x̂ − x)) then shows that Ax̂ is the closest point, and that point is defined as the projection onto the column space. The paragraph explains that the conditions aᵢ · e = 0 are the entries of Aᵀe, which gives the normal equations. Existence comes from the invertibility proof that follows, now worded as "such an x̂ exists and is unique" when the columns are independent.
7. MATH 220 la8: after the PCA recipe, a new paragraph defines the variance along a unit vector u as the sample variance of the coordinates u · xᵢ. It shows that this equals uᵀCu, which is λ for an eigenvector. It defines total variance as the sum of the measurements' variances (the trace of C), and Lesson 7 showed that the eigenvalues add up to the trace. So the fraction is λ₁/(λ₁ + … + λ_d). The `pca_2d` prompt now names λ₁/(λ₁ + λ₂). I checked this in NumPy on the example: the variance along (0.686, 0.728) is 5.154, the eigenvalue. The trace and the eigenvalue sum are both 5.3, and the fraction is 0.973.
8. MATH 230 ps1: the odds-form paragraph now says that two results on one person are not independent in MATH 121's sense. What the multiplication needs is conditional independence given H: P(E₁ and E₂ | H) = P(E₁ | H)P(E₂ | H), and likewise given not H. Then the likelihood ratios multiply. The paragraph says that "independent" evidence in this lesson always means this. The earlier sentence about the second test points ahead to that paragraph. Naive Bayes now names its assumption as the same conditional independence, and the `bayes_update` prompt states it. P2 relies on this definition.

Across courses: no item.

Checks: `node --check` passes on every edited file (cs201, cs201-code, cs210, cs210-code, math220, math220-code, math230, math230-code). `validate_content.js` reports "all good". `check_problems.py` finds 0 problems in 407. `test_dump_course.js` passes all checks. `check_lesson_code.py` reports no mismatches in the four courses. No lesson is over 100 minutes in the slow estimate. The edited lessons are at most 74 minutes (ds1, ds3 72, la8 67).
