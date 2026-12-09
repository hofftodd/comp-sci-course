# Student review: Year 2 Spring

*Round 6, the first to include the optional history and ethics lessons. Written by a student agent started with no context, using the prompt in `CLAUDE.md`. Saved unedited.*

I am a second-year computer science student. Before this term I completed CS 100, WRIT 100, CS 101, CS 102, MATH 120, MATH 121, MATH 130, MATH 131, PHYS 150, CS 201, CS 210, MATH 220 and MATH 230. This term I read CS 220, CS 230, CS 240 and PHYS 250 in full, lesson by lesson, and tried every quiz and practice problem in my head. For several code examples I also checked by hand that the printed outputs match the code. They all matched, so I don't list them.

### CS 220 Algorithms I

#### al2: Greedy algorithms

1. "In some optimal tree the two rarest symbols are siblings at the deepest level (if not, swapping them there can only lower the cost: another exchange argument)." I can't see why the deepest level of an optimal tree must have two leaves that are siblings, where the two rarest symbols could be swapped in. The proof needs that before the swap makes sense, and the notes don't say why it holds.

#### al5: Shortest paths

2. "Since x was finished correctly and its edges were relaxed, d[y] ≤ dist(x) + w(x, y) = dist(y)." I followed the inequality but not the "= dist(y)". It seems to need the fact that the part of a shortest path from s to y is itself a shortest path to y. That fact isn't stated anywhere in the lesson.

#### matchethics: Algorithms that allocate: stable matching and fairness

3. "Another strategy-proof algorithm, top trading cycles, makes every such swap, at the cost of some justified envy." This one sentence is all the notes say about top trading cycles, and "efficiency" in "Stability and efficiency can conflict" is never defined. Yet the first discussion question asks me to choose between deferred acceptance and top trading cycles. I don't know how top trading cycles works, so I couldn't compare the two.

### CS 230 Computer Architecture and Digital Logic

#### ar5: A single-cycle processor

4. P1: "Trace lw x8, -4(x9) through the datapath ... Give the value on each main wire and the control signals." The lesson lists the datapath's parts but has no diagram and never names any wires. I didn't know which "main wires" the problem means. I guessed PC, instruction, register reads, immediate, ALU result, memory data and write-back value, but I wasn't sure that was the intended list.

#### ar7: Virtual memory

5. P3: "sequentially reading a 1 MB array ... For each pattern, give the number of memory accesses and the fraction of them that miss in the TLB." The size of each element read in the sequential case isn't given (bytes? 4-byte words?), so the number of accesses and the miss fraction depend on a guess. The third pattern says "one byte", so I assumed bytes throughout, but I wasn't sure.

### CS 240 Software Engineering I

#### se3: Testing in depth

6. CODE property_check: "gen(rng) makes a random input using the random.Random object rng" and "Create rng = random.Random(seed)". The notes only used the module-level random.seed, random.choice and random.randint. random.Random objects, and why you'd make one instead of seeding the module, haven't been shown. The hint shows rng.randint, so I could guess how to use it.

### PHYS 250 Physics II: Electricity and Magnetism with Computation

#### em1: Charge and electric fields

7. "For a ring of radius R carrying total charge Q, the field on its axis at height z works out by integration to E_z = kQz / (z² + R²)^(3/2)". The integral isn't shown. I could check the result numerically with ring_field_z, but I couldn't derive it from the lesson.

#### em4: Magnetism

8. "Boris found the solution in closed form: compute **v**₁ = **v** + **v** × **t**, then **v**′ = **v** + **v**₁ × **s** with **s** = 2**t**/(1 + **t** · **t**). Deriving that takes some vector algebra". I can't see where **s** = 2**t**/(1 + **t** · **t**) comes from. The code shows the formula works, but I don't understand why.

#### telegraph: From Faraday's laboratory to the Atlantic cable

9. "Once Ørsted had shown that a current deflects a compass needle (Lesson 5)". Ørsted's compass discovery is in Lesson 4: "In 1820 Hans Christian Ørsted noticed that a current in a wire deflected a nearby compass needle". Lesson 5 only mentions him in passing ("Ørsted showed that currents make magnetic fields"). I went to Lesson 5 looking for the discovery and didn't find it.

### Across courses

10. CS 230 Lesson 1 says "the PHYS 250 elective looks at the physics", but PHYS 250 is one of my four courses this term, so I'm unsure whether it's required. This matters because CS 230 Lesson 8 says "The dynamic power of a chip is roughly proportional to CV²f: capacitance, voltage squared and clock frequency" without explaining capacitance or why power goes as CV²f. Within CS 230 neither is explained. I understood it only because PHYS 250 Lesson 2 covers capacitance and the CV² cost per switch, and CS 230 Lesson 8 doesn't point there. A student who skipped the "elective" would meet an undefined term.

## Professor's response

1. CS 220 al2: the Huffman proof now says why the deepest level has two sibling leaves. In an optimal tree every internal node has two children (a node with one child could be replaced by that child, lowering the cost), so the deepest leaf has a sibling, and that sibling is a leaf because nothing lies below the deepest level. Swapping the two rarest symbols into those leaves moves rarer symbols down and more frequent ones up, so the cost can't rise.
2. CS 220 al5: after the inequality, the proof now states the missing fact and its one-line reason: the part of a shortest path up to any vertex on it is a shortest path to that vertex (a shorter way to y followed by the rest of the path would beat the shortest path to u), so dist(x) + w(x, y) = dist(y).
3. CS 220 matchethics: "efficient" (Pareto efficient) is now defined, and the bullet describes how top trading cycles works (students point to their favorite school, schools to their top-priority student, every cycle is assigned and removed) with a three-student example where deferred acceptance gives 1–a, 2–b, 3–c and top trading cycles gives 1–b, 2–a, 3–c, making 1 and 2 better off but leaving 3 with justified envy at a. Both results were checked by running both algorithms in Python. Added a key term for top trading cycles. The discussion question can now be answered from the lesson.
4. CS 230 ar5 P1: the problem now lists the wires it means, all outputs of parts the lesson names (register file's rs1 output, immediate generator, ALU inputs and result, data memory output, write-back value and destination, next PC), and asks for the control signals as the columns of the control table. The answer gives every one.
5. CS 230 ar7 P3: the sequential and strided patterns now say "one byte at a time", matching the answer's 2²⁰ byte reads.
6. CS 240 se3: after the RLE property test, a short paragraph explains that `random.seed`, `random.choice` and `random.randint` share one hidden generator that other code can disturb, and that `random.Random(seed)` makes an independent generator object with the same methods. A three-line example shows two objects with seed 7 giving the same sequence (output checked by running it).
7. PHYS 250 em1: the ring's axial field is now derived in place. Every piece is the same distance √(z² + R²) away, its axial component is kΔq/r² × z/r, the sideways parts cancel, and the Δq's add to Q. The notes say why no real integration is needed here and that most shapes need it. Checked against `ring_field_z` numerically.
8. PHYS 250 em4: the notes now derive **s**. With the z-axis along **t** = (0, 0, τ), the implicit equation becomes two linear equations; elimination gives (1 + τ²)v′ₓ = (1 − τ²)vₓ + 2τv_y and the matching y equation; expanding **v** + **v**₁ × **s** gives the same, and the 1 + τ² is **t** · **t** + 1. The part of **v** along **t** passes through unchanged. Both forms were checked numerically.
9. PHYS 250 telegraph: "(Lesson 5)" is now "(Lesson 4)". I checked the other lesson references in this term's optional lessons (galvanometer force in Lesson 4, transformers and I²R in Lessons 3 and 5); they are correct.
10. CS 230 now stands on its own. Lesson 8 explains capacitance (charge held per volt, Q = CV), why one 0 → 1 → 0 switch costs about CV² (the supply delivers CV at voltage V; half is stored, half heats the wires, and the stored half is lost on discharge), and why f switches a second give power about CV²f, with key terms for capacitance and dynamic power. It points to PHYS 250 Lesson 2 only for the derivation of the half-and-half split, "if you take that elective". Lesson 1's aside now says PHYS 250 is an elective this term and that CS 230 doesn't rely on it.

Checks: `node --check` passes on cs220.js, cs230.js, cs240.js and phys250.js. `validate_content.js` reports "all good". `check_problems.py` finds 0 problems in 407. `test_dump_course.js` passes. `check_lesson_code.py` reports no mismatches in this term's courses. No lesson is over 100 minutes in the slow estimate; the highest among the edited ones is em4 at 80.
