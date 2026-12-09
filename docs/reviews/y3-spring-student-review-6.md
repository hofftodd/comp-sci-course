# Student review: Year 3 Spring

*Round 6, the first to include the optional history and ethics lessons. Written by student agents started with no context, using the prompt in `CLAUDE.md`; the term was split between them, so each part has its own background paragraph and its own numbering (items are cited as A12, B40 and so on). Saved unedited.*

## Part A: CS 330 and CS 360

I am a third-year student. Before this term I completed CS 100, WRIT 100, CS 101, CS 102, MATH 120, MATH 121, MATH 130, MATH 131, PHYS 150, CS 201, CS 210, MATH 220, MATH 230, CS 220, CS 230, CS 240, PHYS 250, CS 310, CS 320, CS 340 and CS 350. I read the full dumped text of CS 330 and CS 360 in lesson order and tried every quiz and practice problem in my head; I did not run any code. Where a lesson cites an earlier course ("CS 210 Lesson 4"), I assumed that course taught what the citation says.

### CS 330 Computer Networks

#### nw1: How networks work

1. "A link of rate R with one-way propagation delay d holds R · d bits in flight." Two sections earlier d was the link's length ("travel the link's length d at the signal's speed s ... d/s"). Here d is a time, and I first read R · d as rate times distance.

2. "This quantity, the bandwidth-delay product, is the window a protocol needs, and it will set the size of TCP's windows". "Window" has not been defined at this point (it is defined in Lesson 5), so I didn't know what kind of thing a protocol "needs" here.

3. "A link of rate R with one-way propagation delay d holds R · d bits" followed directly by "must have R · RTT = 10⁸ × 0.040 ... sent but not yet acknowledged". The first sentence uses the one-way delay and the second uses the round trip. I couldn't tell which one is "the bandwidth-delay product"; the key term says "Rate times delay ... with RTT, the window".

#### nw2: The link layer

4. "longer random damage slips through with probability about 2⁻ʳ. Here is why." The argument that follows proves only the single-bit and burst claims. Nothing explains where 2⁻ʳ comes from.

5. "If D is on port p, the destination already has the frame (it is on the same segment), so filter: drop it." The lesson says a switch has "one [link] per port", so I don't see how the sender and the destination can both be on port p. "Segment" is also Lesson 1's word for the transport layer's unit, and its meaning here isn't explained.

6. Practice P3(e): "A moves to port 3 and sends A → D". C is already on port 3. The lesson never says how two hosts can share a port, so I wasn't sure the situation is possible or what the table should show for C.

#### nw3: IP: addresses and forwarding

7. "type of service (8 bits)" in the header table. This field is never explained, unlike every other field in the table.

8. "discover (from 0.0.0.0 to 255.255.255.255: "is there a DHCP server?")". The only broadcast address explained is a subnet's own ("all host bits 1", e.g. 200.23.31.255). Nothing says what 255.255.255.255 or a source of 0.0.0.0 means.

9. "it acts as a crude firewall". "Firewall" is used here and again in Lesson 5 ("a NAT router (Lesson 3) or a firewall") but isn't explained until Lesson 8.

#### nw4: Routing

10. "Among routes its policy ranks equally, a router's choice has several tie-breaking steps: first the AS's local preference (the policy), then the shortest AS-PATH". If the routes are already ranked equally by policy, I don't understand how the first tie-break can be "the policy" again.

11. "Within an AS, the border routers share what they've learned using internal BGP, and the AS's other routers learn which border router to use for each prefix." I couldn't tell how the other routers learn this (from internal BGP too, or from OSPF?), or how it fits with the link-state tables from earlier in the lesson.

12. Practice P1: "Give the order in which routers are finished". From z, x and w both come out at distance 3. The lesson doesn't say how Dijkstra breaks a tie, so I didn't know which order is expected.

#### nw5: Transport and reliable delivery

13. "The transport layer delivers data to a particular process ... Like TCP and HTTP, it runs only on the end hosts". TCP is itself a transport protocol (Lesson 1's table), so "the transport layer, like TCP" confused me about what is being compared with what.

14. "the checksum is ... over the UDP header and data plus a pseudo-header of the IP source and destination addresses, the protocol number and the length". I couldn't tell whether the pseudo-header is actually sent in the datagram or only included in the sum, or which "length" it uses.

#### nw6: TCP

15. "cwnd grows by 1 MSS per RTT (by MSS/cwnd for each ACK)". The rules are said to be "in units of MSS". If cwnd is a number of segments, MSS/cwnd is a number of bytes, and I can't see how adding that for each ACK gives 1 MSS per RTT; the step isn't shown.

16. "The sections below explain SYN, ACK, FIN and RST, and the congestion-control section explains ECE and CWR." The only later mention is "the receiver echoes the mark back (the ECE and CWR flags)". That doesn't say which flag does what or who sets CWR.

17. "options, such as the MSS, window scaling, selective ACKs and timestamps". Timestamps are never mentioned again, so I don't know what they are for.

18. "The side that sent the first FIN then waits in the TIME_WAIT state ... so that a retransmitted final FIN can still be answered". The lesson never says who sends the last ACK or why a FIN would be retransmitted, so I couldn't follow why the first closer is the one that has to wait.

#### nw7: The application layer: DNS, HTTP and content delivery

19. "The addresses of the .com servers (TTL two days) are almost always cached, so a typical uncached lookup costs one round trip to the authoritative server". If only the .com servers are cached, the resolver still has to ask a .com server and then the authoritative server. That looks like two round trips, not one.

20. "A CNAME lets www.studio.com point to edge.cdc.studio.com". The target is inside the same domain, yet the CDN section says the name is "a CNAME for a name in the CDN's domain". I couldn't tell what "cdc" is or whether this example is meant to be a CDN.

21. "Messages become binary frames belonging to numbered streams". "Frame" has meant the link layer's unit since Lesson 2, and "stream" has meant TCP's byte stream. Neither word is redefined for HTTP/2, and I first read this as link-layer frames.

22. "Suppose 80% of requests hit the edge cache, which is 10 ms away, and the rest go on to the origin, 100 ms away. The average time is 0.8 × 10 + 0.2 × 100". "Go on to" suggests a miss passes through the edge first (10 + 100), but the calculation charges 100. Practice P4 has the same ambiguity.

23. CODE http_parse hint: "data.index(b"\r\n", pos) finds the end of a line ... parts = line.split(" ", 2)". The line comes out of data as bytes, but split is given a str separator and the result is supposed to be strings. The hint never says when to decode.

24. CODE http_parse: "a chunk of size 0 ends the body, followed by optional trailer lines and an empty line". Trailer lines aren't mentioned in the lesson. I don't know what they look like or whether they belong in the headers dict.

#### nw8: Networks in practice

25. "PING example.net (203.0.113.10): 56 data bytes" followed by "64 bytes from 203.0.113.10". Nothing explains why 56 bytes were sent and 64 came back.

26. "a hash of the two addresses, the two ports, a coarse clock and a secret only the server knows". Hashing in CS 201 was for hash tables. The lesson doesn't say why an attacker who knows the hash function can't compute or guess this value.

27. "proves its identity with a certificate signed by an authority the client trusts". "Certificate" and "signed" are not explained in this course; they are deferred to CS 380, which I haven't taken. The same goes for "signed statements" (RPKI, Lesson 4) and "DNSSEC lets zones sign their records" (Lesson 7).

28. Practice P3(b): "Two servers in different pods: how many shortest paths join them?" The lesson says only "there are many equal-cost paths between any two racks". I had to work the count out from the wiring description and am not sure I counted what was intended (for example, whether both servers hang off particular edge switches).

### CS 360 Programming Languages

#### pl2: An interpreter: variables and scope

29. "Renaming a bound variable consistently, without capturing any other name, is called alpha-renaming". "Capturing" is not explained until Lesson 3, so I didn't know what kind of renaming is forbidden.

30. "(if (= d 0) 0 (/ 10 d)) would fail when d is 0". Mini as defined in this lesson has no / operator (OPS has + - * < =).

31. CODE scope_check: "f expects 2 arguments, got 1 in W". The spec doesn't say whether a one-parameter function is reported as "expects 1 arguments" or "expects 1 argument", and the messages apparently have to match exactly.

32. CODE let_star: "A binding list with a repeated name in a let or let* ... raises ValueError". The notes say an inner binding of the same name simply shadows the outer one, and the description of let* says each right-hand side sees "the names before it". I didn't understand why repeating a name in let* is an error.

#### pl3: Functions, closures and the lambda calculus

33. "OCaml's let add x y = x + y has type int -> int -> int, read as int -> (int -> int)". OCaml syntax isn't explained until Lesson 4, and arrow types don't appear until Lessons 5 and 6. I had no way to read "has type int -> int -> int" at this point.

34. "A theorem of the lambda calculus (the standardization theorem) says ... And by the Church–Rosser theorem, all orders that do reach a normal form reach the same one". Both are stated with no reason given. I had to take on trust that normal order always works.

35. "times = λm. λn. λf. m (n f)". The lesson explains succ and plus in words ("applies f once more", "applies f n times and then m more times") but not why m (n f) multiplies.

36. (blocking) Practice P4: "Show that Y g reduces to g (something that Y g also reduces to), so that Y g behaves as a fixed point of g. Why does this give recursion without names?" "Fixed point" is not defined anywhere. The notes say only that the Y combinator "appears in this lesson's practice" and never show how a recursive function such as factorial would be written with it. I could do the reduction, but I couldn't answer the "why" from the lesson alone.

#### pl4: Functional programming

37. "print (take 5 (filter even [1 ..]))" and "print (length [1, 2, error "boom" :: Int])". The "Reading the Haskell" paragraph explains do, :, :: and [1 ..] but not take, even, error or the -- comments. For error I had to guess that it is an expression that crashes when evaluated.

38. "That is why Haskell is also pure, and handles input and output through types that sequence effects explicitly." I don't understand how a type can sequence effects, or how the main = do block just above (which prints three lines in order) fits with "pure".

39. Quiz Q4: "Why does the OCaml compiler warn when a match on a variant type misses a constructor?" The notes call these "sum types"; "variant type" is not used in the lesson.

40. "Never is the type with no values at all, and assert_never's parameter has that type." I couldn't follow how a function whose parameter type has no values can be called at all, or why the call "type-checks" in the case where everything is handled.

#### pl5: Types and type checking

41. "For Mini, a step rewrites the leftmost innermost piece that is ready ... Anything not ready steps inside the leftmost of those parts that is not yet a value". The whole small-step semantics is given in one paragraph of prose with no rules in the Lesson 1 notation. I couldn't tell from "leftmost innermost" versus "steps inside the leftmost of those parts" exactly which sub-expression steps in, say, (+ (+ 1 2) (+ 3 4)) after the first step.

42. "soundness is usually proved as two lemmas, by structural induction on typing derivations". Lesson 1 defined structural induction on expression trees. Induction "on typing derivations" isn't explained, and no case of either lemma is shown, so I don't know what such a proof looks like.

43. "(let (x v) e2) becomes e2[x := v], substitution as in Lesson 3". The substitution for let was defined in Lesson 2; Lesson 3's is the capture-avoiding one for lambda terms. I wasn't sure which is meant, or whether renaming is needed here.

#### pl6: Type inference and polymorphism

44. "A type constructor that keeps the direction is covariant." "Type constructor" is not defined. In Lesson 4 "constructor" meant an alternative of a sum type (Circle, Rect), which doesn't fit here.

45. "Here is why that makes any such function r (such as reverse) commute with map." "Commute" isn't defined before the argument starts; I only worked out what was being claimed from the last sentence ("reverse(map(f, xs)) equals map(f, reverse(xs))").

46. "every type variable in it that isn't constrained by anything else in scope is turned into a "for all"". "Constrained by anything else in scope" is vague. The next paragraph says "appears in the type of something else in scope", which seems to be a different and more precise condition; I wasn't sure they are the same rule.

47. "(id true) uses 't5 → 't5 and (id 1) uses 't7 → 't7". I couldn't see where the numbers 5 and 7 come from. Nothing shows the fresh variables being counted for this program.

48. CODE hindley_milner: "the starter contains a working monomorphic version". "Monomorphic" is not defined in the lesson.

49. "Allowing polymorphic parameters makes inference undecidable, which is why ML stops here". No reason is given. Just before, the lesson says the rejected example fails because "a parameter's type must be a single type for the whole body", which reads like a rule rather than a consequence of anything.

#### pl7: State, parameter passing and objects

50. "the larger cost is that the compiler usually can't inline it", and Practice P4: "Why can't the C compiler inline s->vt->area(s) in area_of?" "Inline" is not explained in this course, and I don't recall it being defined earlier.

51. "Call-by-name (Algol 60): the argument expression is passed unevaluated ... Assigning to the parameter assigns to the argument expression in the caller's environment". Practice P3 asks what f(x, x) does under call-by-name when the function assigns a = a + 1. The Python model in the notes (double_by_name) only reads the parameter, so I had nothing showing how an assignment through a by-name parameter works.

52. "except in specific constructs (Scala's by-name parameters, macros)". "Macros" is not explained here; Lesson 8 later gives a one-line gloss for Rust macros only.

53. CODE store_passing: "(begin e ...), returning the last value (0 if empty)". The notes' interpreter returns None for an empty begin (value = None). The two disagree, and I wasn't sure whether to follow the notes' code or the problem text.

#### pl8: Memory management and language design

54. "Swift and Objective-C also count references, without a cycle collector, so programmers mark back-pointers as weak; Rust's Rc type does the same with Weak." Rust, Rc and Weak appear here before the Rust section. Rc is glossed only later ("Rc (reference counting)").

55. "println!("{}", total(&b));" and the rule "any number of shared references &T ... or exactly one mutable reference &mut T". The "Reading the Rust" paragraph doesn't say that writing &b or &mut v in an expression is what creates a borrow, or what fn and -> i32 mean. Practice P4(c) ("let r = &mut v; let q = &mut v; r.push(2);") depends on reading &mut v as an expression.

56. "modern collectors also run mostly concurrently with the program". The copying collector just described moves objects and updates every reference. I don't see how that can happen while the program is running and using those references, and nothing is said about it.

### Across courses

57. Both courses defer to CS 380, which is neither in my completed courses nor one of this term's two. CS 330 Lesson 8 says "How the encryption, signatures and key agreement work ... is the subject of CS 380" and its firewall problem says "If you are also taking CS 380, its packet-filter problem uses a different, four-field rule format". CS 360 Lesson 8 says "CS 380 shows such attacks". I couldn't tell whether I am expected to be taking it alongside these. Without it, the security material in CS 330 Lesson 8 (certificates, signatures, the secret hash in SYN cookies) rests on ideas I haven't been taught.

58. CS 360 refers to "the CS 365 elective" twice (Lesson 1: "Parsing ... is a subject of its own (CS 320 Lesson 5, and the CS 365 elective)", "the CS 365 elective builds one"). I haven't taken it and it isn't in this term, so I don't know whether anything in CS 360 assumes it.

59. "Frame" means different things in the two courses and inside CS 330: a link-layer frame (CS 330 Lesson 2), an HTTP/2 frame (CS 330 Lesson 7) and a stack frame (CS 360 Lessons 4 and 8). Only the first and last are defined.

60. Both courses reuse a symbol or term with two meanings within the same course without flagging it at the second use: in CS 330, "segment" (TCP's unit and an Ethernet segment) and d (length, then delay); in CS 360, "constructor" (a sum type's alternative, then "type constructor") and "substitution" (of values for variables in Lessons 2 and 3, of types for type variables in Lesson 6; only the key-terms list marks the difference).

## Part B: CS 370 and CS 380

I am a third-year student who has finished the courses up to and including CS 310, CS 320, CS 340 and CS 350, and I am taking CS 370 and CS 380 this term. I read the full text of both courses (`/tmp/cs370.txt` and `/tmp/cs380.txt`, produced with `scripts/dump_course.js`), including the optional lessons, and tried each quiz and practice problem in my head. Where the notes point back to an earlier course ("MATH 230 Lesson 8", "CS 210 Lesson 6"), I took the reference on trust, because I was told to read only these two files.

### CS 370 Introduction to AI and Machine Learning

#### ml1: Search: state spaces, uniform cost and A*

1. "Uniform-cost search is correct but expands every state that is cheaper to reach than the goal, including A and D". D costs 3 + 5 = 8 to reach, and the goal also costs 8. D is not cheaper than the goal, so I don't see why the rule as stated says it is expanded (the printed output does show D expanded).

2. "Any other goal t′ still in the heap has, by the same argument, an entry on its cheapest path with priority ≤ g*(t′) + 0, and that entry wasn't popped first, so g*(t) = f(t) ≤ g*(t′)." I couldn't follow this step. It talks about a goal t′ "still in the heap" but doesn't say what happens if t′ hasn't been pushed at all. I also couldn't see which part of step 2 is "the same argument".

3. "By step 1 applied along the rest of the path, this is ≤ g*(n) + h(n)". Step 1 was stated for g(n′) = g(n) + c "if n′ is reached through n". Here it is applied to g* values along a path the search hasn't necessarily followed, and the notes don't say why that is allowed.

#### ml2: Games and constraint satisfaction

4. "With n variables, at most c binary constraints and domains of size at most d, each arc can be put back at most d times (once per deleted value of its target), and checking an arc takes O(d²), so AC-3 runs in O(cd³)." n is introduced and never used. I also couldn't tell which variable is the "target" of an arc Z → X: the values are deleted from X, but the arc put back is Z → X.

5. "With random order it evaluates about b^(3d/4) for moderate b." No reason is given, and I don't know what "moderate b" means.

6. "For easy Sudoku puzzles, arc consistency with "all different" reasoning solves the puzzle with no search at all." "All different" reasoning is never explained. The lesson only handles "≠" constraints between pairs.

#### ml3: Reasoning under uncertainty

7. "eˢᶜ / Σ e^(sc′) = eˢᶜ⁻ᵐ / Σ e^(sc′ − m)". I couldn't read "sc′". I guess it means the score of another class c′, but c′ is not introduced and the sum doesn't say what it runs over.

8. "Smarter exact algorithms (variable elimination) reuse partial sums ... and are fast on networks shaped like trees". "Networks shaped like trees" is not defined. The alarm network has a node with two parents, and I can't tell whether it counts.

#### ml4: Learning from data: linear regression and gradient descent

9. "There is no good learning rate." followed by the paragraph starting "The MSE of a linear model is a quadratic function of the parameters". The step "The gradient is (2/n) A^(T)(A**θ** − **y**), and it is zero at the minimum **θ***; subtracting the two gives ∇L(**θ**) = H(**θ** − **θ***)" uses the matrix form of the gradient before it is derived; the derivation only appears later, in "The normal equations". The paragraph also switches between the parameter orders (b, w₁, w₂) and **w**, b, and I had to reread it several times.

10. "Solving this 3 × 3 system by Gaussian elimination ... gives b ≈ 22.361". The text and code just before it are about det(H − λI) = 0 and eigenvalues, so "this 3 × 3 system" seemed to refer to H. It took me a while to realise it means A^(T)A **z** = A^(T)**y** from two code blocks earlier.

11. P3: "the normal equations stop having a unique solution. Why, and what is the usual fix?" (blocking for the second half). I could answer why (the three one-hot columns add up to the column of ones). The lesson never says what the usual fix is.

12. "(A third use of α in this course ...)" and then λ. In this lesson λ_k is an eigenvalue ("H**v**_k = λ_k**v**_k"). In Lesson 5 λ is "the regularization strength", with no remark that it is a different λ, although every reuse of α gets a remark.

#### ml5: Classification and honest evaluation

13. "hyperparameters, the settings that aren't learned by training, such as k, the learning rate or the regularization strength λ". Regularization and λ have not been introduced yet; they come two sections later. The same goes for "(The lam parameter is for regularization, below; here it is 0.)" in the first code block.

14. "if it sent some **z** to **0**, then **z** · (A^(T)A + nλD)**z** = |A**z**|² + nλ Σw_j² would be 0". The step from **z** · A^(T)A**z** to |A**z**|² is not shown, and I had to work out that **z** · D**z** leaves out b².

15. "7-NN underfits: with 8 training points left, a vote of 7 of them nearly always follows the overall majority." The table gives leave-one-out accuracy 4/9 for k = 7, which is worse than always guessing the majority (5/9). The sentence doesn't explain why following the majority gives fewer than half right; the reason is that removing a point changes which class is the majority.

#### ml6: Decision trees, ensembles and clustering

16. "The weighted average is ... ≈ 0.694, so the gain is 0.940 − 0.694 = 0.247 bits." 0.940 − 0.694 is 0.246, not 0.247. The code prints 0.247, so the hand calculation and the code disagree in the last digit.

17. "in gradient boosting, each new tree is fitted to the current errors, the residuals y − F(**x**) of the ensemble F so far ... so this is gradient descent in which each step changes the predicted function rather than a vector of parameters". So far trees only classify yes/no. A tree that is "fitted to" numeric residuals (a regression tree) hasn't been shown, so I couldn't picture what is being fitted.

18. "So each tree has about a third of the data as a free validation set, its out-of-bag examples, and the ensemble's error can be estimated without a separate split." It isn't explained how per-tree left-out examples give an error estimate for the whole ensemble, since every example was used by most of the trees.

#### ml7: Neural networks and backpropagation

19. CODE autograd: "the topological sort in backward must use an explicit stack rather than recursion" (blocking for that test). The notes only show the recursive `visit`. With an explicit stack I couldn't see how to append a node after all its parents have been finished, and neither the hint nor the lesson shows it.

20. "ReLU ... max(0, z), with derivative 0 for z < 0 and 1 for z > 0." Nothing is said about z = 0, and the same paragraph criticises the step function because "its derivative is 0 everywhere it exists". I didn't know what an implementation should use at 0.

21. "Its hidden units ended up computing something like the OR and AND features above". Nothing printed shows the hidden units' values or weights, so I couldn't check this.

#### ml8: Language models, and the limits of AI

22. "the exponential of the average cross-entropy loss per token (Lesson 5's loss, now over a vocabulary)". Lesson 5's loss had two terms for labels 0 and 1. The many-class version, "−ln P(the actual next token)", only appears three sections later, so at this point I couldn't see how the two are the same loss.

23. "Our add-one model has perplexity 4.62 on its own training sentences (the unsmoothed one 1.71 ...), and 5.97 on "the dog saw the cat"." No calculation is shown for any of the three numbers. They are deferred to the programming problem.

24. "then multiply and shift each entry by learned amounts" (layer normalization) and "a small two-layer network to each position separately". The sizes of these parts, and why you rescale after just standardizing, are not explained. I could not follow the transformer block as more than a list of names.

25. "a gradient step raises the log-probability of that response's tokens if its score is above average (lowers it if below)". The loss being differentiated is not written down, so I couldn't connect this to gradient descent on a loss as in Lessons 4–7.

26. "Security. ... (prompt injection); CS 380 treats this with the other injection attacks, CS 240 Lesson 8's SQL injection among them." See item 49: I could not find prompt injection anywhere in CS 380.

#### Optional lesson: symbolic

27. "Whether that pattern will continue is one of the open questions that Lesson 8 discusses." Lesson 8's last section is "Limits and risks" (hallucination, bias, evaluation, privacy, security, cost). I could not find any discussion of whether search and learning will keep winning.

28. Discussion question 2: "Lesson 5 showed that a learned classifier can fail on data unlike its training set." Lesson 5 covers overfitting and held-out data drawn from the same data. I don't remember it showing failure on data unlike the training set.

#### Optional lesson: oversight

29. "a calibrated score in place of a bare "match"". "Calibrated" is not defined in this course.

### CS 380 Security Fundamentals

#### sc1: Thinking about security

30. `("phishing of an admin", 0.50, 200_000)`. Phishing is used here, and again in Lessons 3 and 8, and is never defined in this course. The nearest thing is Lesson 3's "a convincing fake login page".

#### sc2: Symmetric cryptography

31. "it is indistinguishable from a permutation chosen uniformly at random, even after seeing the encryptions of blocks of their choice". I don't know what "indistinguishable" means precisely here: who is doing the distinguishing, and with how much computing time.

32. "CBC needs the message padded to a whole number of blocks, and padding has caused real attacks (a server that reveals whether a decrypted message had valid padding lets an attacker decrypt it byte by byte, the padding oracle attack)". What valid padding looks like is never shown, and neither is how to decrypt in CBC, so I couldn't see how learning "valid or not" reveals bytes.

33. "The standard choices are AES-GCM (CTR mode plus a fast tag) and ChaCha20-Poly1305." ChaCha20 and Poly1305 are not explained at all, and the same pair reappears in Lesson 4's TLS handshake.

#### sc3: Hashes, MACs and passwords

34. "Three properties, from weakest to strongest". I couldn't tell in what sense collision resistance is "strongest": harder for the attacker to break, or a stronger demand on the hash. The birthday section then says collisions are easier to find (2^(n/2)) than preimages, which seemed to point the other way.

35. "HMAC is provably a secure MAC if the compression function behaves like a PRF". The compression function f(state, block) has no key, and a PRF was defined in Lesson 2 as a keyed function, so I didn't understand which input plays the key.

36. "(HMAC-SHA1 is still fine here: HMAC's security doesn't rest on collision resistance.)" No reason is given, and the lesson has just said SHA-1 is broken.

37. P1: "How many bits would keep the chance negligible for 10¹² files?" (blocking for this half). The lesson only gives the 50% point (1.18√m). There is no formula for the collision chance at smaller numbers of draws, and no number for "negligible".

38. "a 96-bit random nonce is expected to repeat only after about 2⁴⁸ messages, which is why AES-GCM users are told to change keys long before that". "Long before" has no number, and item 37's missing formula is exactly what would be needed to say how long before.

#### sc4: Public-key cryptography

39. "With a 2048-bit prime, no known classical algorithm is fast enough." "Classical" as opposed to what? Nothing else in the course says.

40. "a number g whose powers mod p run through many values (a generator)". "Many" is vague. I couldn't tell whether g must give all of 1 … p − 1 or whether fewer is acceptable.

41. "ClientHello: the client sends a random value, the cipher suites it supports". "Cipher suite" is not defined. It is also not explained what the two random values are for.

42. "The CS 330 networks course, taken alongside this one, places TLS between TCP and HTTP". I am not taking CS 330 this term (see item 50), and TCP is not explained in this course.

43. "The number encrypted is X ‖ Y, which fills almost all of n." With a 2048-bit n, the notes don't say how long m ‖ zeros is or how many zero bytes there are, so I couldn't check "fills almost all of n" or see how large a message fits.

#### sc5: Memory safety

44. "for position-independent executables, the program itself". "Position-independent executable" is not explained here.

45. Figure caption "canary, 8 unused bytes, then buf of 16 bytes" versus the first frame, where "buf occupies the 16 bytes from %rbp − 16 to %rbp − 1". It isn't explained why buf moves to %rbp − 32 and where the 8 unused bytes come from, beyond "The compiler moves buf down".

46. "return-oriented programming chains short existing instruction sequences that end in ret." I couldn't see how sequences get chained. I assume the attacker writes a list of addresses on the stack, but the lesson doesn't say.

#### sc6: Web security

47. "DOM-based XSS (the page's own JavaScript copies text from the URL into the page with innerHTML)". "DOM" is never expanded or explained. The lesson also relies on JavaScript calls that it doesn't explain: `innerHTML`, `textContent`, `document.cookie`, `fetch`, and `new URLSearchParams(location.search).get("name")` in P2.

48. "The browser submits the form to the bank and, under the old rules, attaches your bank session cookie." "The old rules" is not explained at this point. I only guessed what it meant after reading the SameSite bullet below.

49. (From CS 370 ml8, item 26.) CS 370 says prompt injection is treated in CS 380 "with the other injection attacks". This lesson covers SQL injection, XSS and CSRF, and prompt injection is not in the course text. The only language model in CS 380 is the help chatbot in Lesson 1's P1.

#### sc7: Access control and side channels

50. No confusion in this lesson beyond earlier-course references, which I took on trust. (My note about CS 330 is in "Across courses".)

#### sc8: Security in practice

51. `ipaddress.ip_network("10.20.0.0/16")` and P1's "the office network 192.0.2.0/24". The "/16" and "/24" notation is never explained. The CODE problem later names it "CIDR notation" without explaining it either. I can see that /16 gave 65,536 addresses but not the rule.

52. "TCP 443", "SSH (TCP 22)", `"tcp", "udp"`, "IPsec or WireGuard", "send packets with any source address". TCP, UDP and ports are used as known, with only "(The networks course, CS 330, explains why IP and TCP give so little protection on their own.)" as explanation.

53. P1: "Write rules for a stateless packet filter". The notes describe a packet filter in one sentence and show no example rule or rule format. A format only appears in the CODE problem after it.

#### Optional lesson: stockpile

54. "Lesson 8's advice, to keep an inventory and apply updates promptly". Lesson 8 says "update promptly" and to pin versions in a lockfile. It never mentions keeping an inventory.

### Across courses

55. CS 380 treats CS 330 inconsistently, and it doesn't match my term. Lesson 4 says "The CS 330 networks course, taken alongside this one". Lesson 8's firewall problem says "If you are also taking CS 330". My courses this term are only CS 370 and CS 380, and CS 330 is not among the courses I have completed, yet CS 380 Lesson 8 depends on its material (items 42, 51, 52).

56. CS 370 Lesson 8 promises "CS 380 treats this [prompt injection] with the other injection attacks". CS 380 does not (items 26 and 49).

57. Greek letters are reused across the two courses with uneven warnings. CS 370 flags each reuse of α (alpha-beta, normalization, learning rate) but not λ (eigenvalue in Lesson 4, regularization strength in Lesson 5). "Nonce" in CS 380 Lesson 2 is "a value that must never repeat for a given key", and then appears in Lesson 6 as a CSP `'nonce-4f9c2a'` attribute with no comment on whether it is the same idea.

58. Both courses use "PRF"/"indistinguishable" (CS 380) and "NP-hard" claims (CS 370: smallest tree, k-means, exact inference) as bare facts. The NP-hard ones I could accept from CS 320. The cryptographic definitions have no earlier course behind them that I know of (item 31).

## Part C: CS 365

I am a third-year student. I have completed CS 100, WRIT 100, CS 101, CS 102, MATH 120, MATH 121, MATH 130, MATH 131, PHYS 150, CS 201, CS 210, MATH 220, MATH 230, CS 220, CS 230, CS 240, PHYS 250, CS 310, CS 320, CS 340 and CS 350. I have not taken CS 360 or CS 370. I read the whole of the CS 365 dump (six core lessons and two optional lessons) in order and tried every quiz and practice problem in my head.

### CS 365 Compilers

#### cp1: Compiler structure and lexing

1. "x+++++y as x ++ ++ + y, which is a compile error, even though x ++ + ++ y would have been legal." I can see how the tokens come out, but not why `x ++ ++ + y` is an error. Nothing says what is wrong with applying `++` twice.

2. "Tools called lexer generators (lex, flex, re2c) do exactly this from a list of expressions." The key term then lists only "(lex, flex)". re2c is named once and never described, so I don't know if it is the same kind of tool.

#### cp2: Parsing

3. "expr := unary (BINOP unary)* -- grouped by the precedence table below". BINOP is not one of the token kinds from Lesson 1, and the grammar's legend (which explains |, ( )*, ?, quoted symbols, NAME and NUM) doesn't define it. The "--" comment notation isn't explained either. I assumed BINOP means "any of the operators in the table".

4. "Our parser looks two tokens ahead (peek(1)), which makes this one choice LL(2)." The grammar also has "primary := ... | NAME | NAME '(' ... ')'", two alternatives that both begin with NAME. That looks like a second place where one token can't choose, and `primary` does look at the following token to decide. The text says the assignment/expression-statement choice is the only one, so I couldn't tell whether `primary` breaks LL(1) too.

5. "T′ and F check the same way, so the grammar is LL(1)." Only FOLLOW(E) and FOLLOW(E′) were worked out. To check T′ I need FOLLOW(T′), which needs FOLLOW(T), which needs the "if β is nullable" rule applied to E → T E′ and E′ → + T E′. That is the first use of that rule with a non-empty nullable β, and it is skipped.

6. "each kind of token says how it starts an expression ... and how it continues one already parsed on its left ..., together with its binding power." "Binding power" isn't defined. I guessed it is the same thing as the precedence number, but the text doesn't say so.

7. "the bytecode compiler in Nystrom's Crafting Interpreters is built around one." I don't know what this is (a book? a program?). It is given with no explanation, and "bytecode compiler" is only introduced in Lesson 4.

8. "Parser generators such as yacc and Bison instead build **LR** parsers, which read tokens onto a stack and decide which rule to apply only after seeing the whole right-hand side." I couldn't form a picture of how a parser "decides which rule to apply" after reading tokens onto a stack. There is no example, and I don't see why this handles left recursion.

9. P4: "Describe how panic-mode recovery would handle this program ...: which messages appear, and where does parsing resume after each?" The notes say only "skip tokens until a synchronizing token where a new statement probably starts (after ;, or at }, var, if, while)". For the second mistake (`var x: int = ;`) the token at which the error is found is itself a `;`. I can't tell whether parsing resumes right after that `;` (at `return`) or skips on to the next `;` and loses `return x;`. I also don't know whether the first error's offending token `var` counts as an immediate synchronizing token. I could only guess at the answer.

10. CODE first_follow: "The end of input is the terminal "$", which is in FOLLOW(start)." The notes call the end-of-input token eof everywhere ("Put eof, the end of input, in FOLLOW of the start variable"; "FOLLOW(E) = {), eof}"). The switch to "$" isn't explained.

#### cp3: Semantic analysis

11. "The resolver replaces every ("var", name) by ("local", slot)" versus `type_of`, which has `if kind == "var": ... scopes.lookup(e[1])` and no case for "local". I couldn't work out the order of the two. If the resolver runs first, `type_of` never sees a "var" node and can't look up a type by name. If the type checker runs first, then "Once the checker knows which declaration each use refers to, it can record that in the tree" suggests they are one pass, but the code shows two separate things, with separate scope stacks storing different info (type in one, slot in the other).

12. "A symbol table maps each name to what the compiler knows about it: for a Mini variable, its type (and later its storage slot)". In the `Scopes` example the info stored is just the string "int" or "bool", and in the resolver problem it is just a slot number. I never see a table holding both, so I don't know what "and later" means in practice.

13. CODE type_checker: "first, one pass over the functions records each signature (reporting repeats; the first definition is the one used). Then each function is checked in order". When the second definition of a repeated function is checked, I can't tell which result type its `return` statements are compared against (its own or the first definition's). I also can't tell whether its body is checked at all.

#### cp4: Code generation for a stack machine

14. "a || b is the mirror image: if a is non-zero, the answer is 1 without computing b." The instruction set has only `jumpz` (jump if zero) and no jump-if-non-zero, so the code can't literally be the mirror image of the && code. P2 ("Write the bytecode for a || b ... following the pattern of &&") left me unsure whether I am meant to add a `not`, or rearrange into `jumpz` over a `const 1` and `jump`. The notes show neither.

15. "For the recursive factorial and the GCD program from Lesson 1, the compiler you write in the second programming problem produces:". Only the factorial source and listing follow. The GCD program's bytecode is never shown; there is only the later sentence "For gcd, whose body declares t, the function begins with alloc 1".

16. `def patch(self, at, target): self.code[at] = (self.code[at][0], target)` together with "call targets are backpatched too". A call instruction is ("call", t, n), and this `patch` would drop the n. The notes don't show how a call is patched, and the hint for the codegen problem says to "Reuse the notes' CodeGen methods".

17. Sidebar: "For def f(a, b): return (a + 2) * b, Python 3.12 prints:" followed by a listing whose left column shows 3 and 4, with "The left column is the source line". The function is written on one line, so I don't understand why two different line numbers appear (or why they are 3 and 4).

18. Sidebar: "RESUME 0" appears as the first instruction in the listing and is never mentioned in the explanation.

#### cp5: Intermediate code and optimization

19. "temporaries (v1, v2, …), new variables the compiler invents (named with a v, not a t, ...)" versus, in the table directly below, `("neg", "t", "a"), ("not", "t", "a")` written as "t = -a, t = !a", and later "t = 4 * 2 becomes t = 8". The text says temporaries are never called t and then uses t as a result name three times.

20. The TAC instruction table lists arithmetic, copy, neg/not, label/jump/jumpz, print and return. There is no instruction for calling a function or passing arguments. Mini has function calls, and the lesson talks about "Inlining replaces a call by a copy of the callee's body". Lesson 6 talks about values "live across a call" and has a practice problem with "x = f(a)". I don't know what a call looks like in this IR, or what `uses`/`defines` would return for it.

21. "Operands are variables, constants, or temporaries" and `Lower.expr` returning `e[1]` (the name) for a "var" node. Lesson 4 went out of its way to say a name alone can't distinguish two declarations when there is shadowing. Here the TAC uses bare names again and nothing says what happens to a shadowed variable, or whether the input is Lesson 3's resolved tree (which has "local" nodes that `Lower.expr` doesn't handle).

22. "That last line is the rule every optimization obeys: preserve the program's meaning exactly, including its errors. Folding 8 / 0 would crash the compiler". The code and output immediately before this sentence are the neg/not example, whose last item is 'z = 1'. I had to go back two code blocks to find that "that last line" means `q = 8 / 0`.

23. "with b blocks and v variables there are at most bv additions before every round is unchanged." Each block has two sets (in and out), each of which can receive up to v variables, so I count up to 2bv additions. I can't see where bv comes from.

24. "which assignments may reach a point (reaching definitions, run forward), which expressions are already computed (available expressions), and more." Both analyses are named in one clause each. I don't understand what "an assignment reaching a point" means or how the equations would look "run forward".

25. "We keep every div and mod, which might divide by zero" (notes, and `remove_dead` does exactly that) versus CODE dead_code: "except a div or mod whose divisor isn't a non-zero constant (it might fail)". The problem's rule differs from the notes' code that I am told I "may copy", and the double negative took several readings. I think it means a dead `x = a / 2` is deleted but a dead `x = a / b` is kept.

26. P4: "Which instructions survive, and why does the division survive even though d is dead? What would happen in a second round?" Working it by hand, every instruction survives: the kept division reads c, which keeps `c = a * 2`, which keeps `a = b + 1`. So a second round does nothing. The question's wording made me think I had made a mistake, because it seems to expect something to be deleted.

27. CODE dead_code: "any other block is named "B" followed by its position in the list of blocks, counting from 0" and "blocks maps each name to its list of instructions (possibly empty, for a label followed directly by another label)". It isn't stated what happens if the code is empty. The hint also doesn't settle whether a label that comes immediately after a jump creates one block or an empty unlabeled block plus a labeled one ("a label always starts a new pair, and so does an ordinary instruction when the current pair's last instruction is a jump or return").

#### cp6: Register allocation and the back end

28. "load into a fresh temporary just before each use: c1 = load c right before v4 = v3 + c1" and "store after each definition". Lesson 5's TAC has no load or store instruction, and none is added here. `select` has no case for them, so I don't know what they are as tuples or what RISC-V they become.

29. `select` is described as "Translate one TAC instruction to RISC-V", and the text says "most TAC instructions map to one instruction". The function has no case for neg, not or print. For ("neg", d, a) it would reach `src(ins[3], "t6")` and fail, and for ("print", x) it would look up `reg[ins[1]]` as a destination. Nothing says these are deliberately left out or how they would be translated.

30. "mv a0, {a}" / "mv {d}, {a}" in `select`. The lesson explains slt, xori, seqz, snez, beqz and li, but not mv. I assumed it copies a register.

31. "sort the variables' live ranges by start and assign registers in one sweep". "Live range" hasn't been defined. Liveness so far is sets of variables per point or per block, not ranges with a start.

32. "Coalescing merges the vertices of a copy d = s when they don't interfere ...; much of the code that lowering produces is copies." Lesson 5 said the opposite about its own lowering: "the last instruction writes straight into x instead of a fresh temporary that would then need a copy". The running examples contain copies only of constants.

33. "Precolouring fixes some vertices in advance" and then "Colouring the example with parameters precoloured: v1 interferes with a, b and c, so it needs a fourth register, say a3". The simplify/select algorithm as given has no step for vertices that already have a colour. I don't know how precoloured vertices take part in simplify (are they ever removed? can they be spill candidates?).

34. "At -O0, Clang keeps every variable in the stack frame ... including a prologue that saves ra and s0 and moves sp". "Prologue" is used without definition in this course. I guessed it from context.

35. "special φ instructions merge versions where control flow joins". I couldn't tell what a φ instruction actually does (what it takes and what it produces). It is mentioned in one clause and again in the key term.

36. CODE graph_coloring: "Chaitin's simplify-and-select allocator with optimistic spilling, exactly as in the notes." The phrase "optimistic spilling" never appears in the notes. I assume it refers to "A spill candidate might too [get a colour], if its neighbours happened to share colours", but I am not sure.

37. CODE graph_coloring: "Otherwise remove the vertex with the smallest cost[v] / degree". The notes' rule "a parameter counts one definition on entry" is part of how cost was computed in the worked example. Here cost is passed in, which is fine, but nothing says what to do if k is 0 or a stuck vertex has degree 0 (division by zero). I think that can't happen for k ≥ 1.

#### parsehist: The parsing problem (optional)

38. "With its companion lex, which generates the scanner of Lesson 1 from regular expressions". Lesson 1 never uses the word "scanner"; it says "lexer" throughout.

39. "yacc reports a "shift/reduce conflict" in terms of the states of its automaton." "Shift" and "reduce" are not explained anywhere, so I can't tell what is conflicting with what.

40. "a generalized form of LR drives the incremental parsers that many editors use". "Generalized LR" and "incremental parser" are both undefined.

#### benchgame: Optimizing for the test (optional)

41. "CS 370 Lesson 5 called this overfitting, and warned against evaluating on data that was used for tuning. The remedy is the same". I haven't taken CS 370. It isn't among my completed courses, and the sentence is written as if I had. "The remedy is the same" refers to something I haven't seen.

### Across courses

42. Lesson 1 mentions "CS 360, a course offered this term" and says nothing depends on it, which is fine. The optional ethics lesson relies on "CS 370 Lesson 5" in the past tense, although it is not a prerequisite I have completed (item 41).

43. The end-of-input marker has three names within this one course: the token kind "eof" (Lessons 1 and 2), "EOF" in the grammar ("program := function* EOF"), and "$" in the first_follow problem (item 10).

44. The tree format changes between lessons without one statement of which form each phase takes. Lesson 3's resolver produces ("local", slot) nodes. Lesson 3's `type_of`, Lesson 4's `CodeGen`, the Lesson 4 codegen problem and Lesson 5's `Lower` all take ("var", name) nodes. Lesson 4 explains its own choice, but Lessons 3 and 5 don't (items 11 and 21), so I never saw the resolved tree actually used by any later phase.

45. Lesson 1's pipeline says the second back end goes "tree to IR, optimized IR, then RISC-V". Function calls, print, neg/not and spill loads/stores have no path through it as shown: there is no TAC for calls (item 20), no `select` case for print/neg/not (item 29), and no TAC or `select` case for load/store (item 28). Only the bytecode route can compile a whole Mini program such as the gcd example.

## Professor's response

*Each course was revised by its own professor agent, which also fact-checked the course's two optional lessons against their sources. Items are cited by part letter and number. Fixes that fell outside a course's main data file (programming-problem prompts and hints, and new or corrected source entries in `data/program.js`) were applied afterwards as the professors specified.*

### CS 330 Computer Networks

- **A1.** Lesson 1, "The bandwidth-delay product": the one-way propagation delay is now called *t*, with a note that it is a time (the earlier *d*/*s*), not the length *d*, and the phrase "a rate times a time" is spelled out with a worked 100 Mb/s × 20 ms example.
- **A2.** Same paragraph: "window" is now glossed where it is first used (the limit on data sent but not yet acknowledged, with a pointer to Lessons 5 and 6), and the paragraph explains why a sender needs *R* · RTT outstanding to keep the path busy.
- **A3.** Same paragraph and the key term: the one-way quantity *R* · *t* is now only "bits in flight on a link", and the text states that "bandwidth-delay product" always means *R* · RTT from here on. The key term was rewritten to match.
- **A4.** Lesson 2, CRCs: added the argument for 2<sup>−r</sup> (a random error leaves one of 2<sup>r</sup> equally likely remainders, and only the zero remainder is missed), and marked the existing argument as covering the two guarantees.
- **A5.** Lesson 2, "Switches": the filter rule no longer uses the word "segment". It now says a port's link can lead to several hosts, through another switch or a shared cable, which is when source and destination are on the same port.
- **A6.** Lesson 2, practice P3: part (e) now says port 3's cable goes to a small second switch that C and A both plug into, so the final table A:3, C:3 is explained.
- **A7.** Lesson 3, header table: "type of service" now has a gloss (6 bits to ask for priority treatment, usually 0, and 2 bits for the congestion mark of Lesson 6).
- **A8.** Lesson 3, DHCP: added that source 0.0.0.0 means "I have no address yet" and that 255.255.255.255 is the broadcast address for whatever network the sender is on, never forwarded by routers.
- **A9.** "Firewall" is now glossed at both early uses (Lesson 3's NAT paragraph and Lesson 5's middlebox sentence), each with a pointer to Lesson 8.
- **A10.** Lesson 4, BGP: the route-choice paragraph was rewritten. Local preference is now introduced as the number that expresses the policy, it is the first step, and AS-PATH length and hot-potato apply only among routes still tied.
- **A11.** Lesson 4, BGP: the internal-BGP sentence now says that border routers tell the AS's other routers, over BGP sessions inside the AS, which border router is the exit for each outside prefix, and that the intra-domain (link-state) protocol supplies the path to that border router.
- **A12.** Lesson 4, practice P1: the question now says that when two routers tie, either may be finished first and the distances and table come out the same (the answer already said "take either").
- **A13.** Lesson 5, opening paragraph: replaced "Like TCP and HTTP, it runs only on the end hosts" with "Its protocols, TCP and UDP, run only on the end hosts, as the application layer's do; routers in between look no higher than the IP header".
- **A14.** Lesson 5, UDP: the text now says the pseudo-header is never sent, that each side builds it from the IP header and includes it in the sum, and that its length is the UDP length (the same value as the header's length field).
- **A15.** Lesson 6, congestion avoidance: replaced "by MSS/cwnd for each ACK" with the step in the lesson's units: each ACK adds 1/cwnd of an MSS, a window brings back cwnd ACKs per RTT, so the growth is cwnd × 1/cwnd = 1 MSS per RTT.
- **A16.** Lesson 6, ECN paragraph: now says where the mark is (two bits of the IP type-of-service byte), that the receiver sets ECE on its ACKs, and that the sender reduces its window and sets CWR to tell the receiver to stop echoing.
- **A17.** Lesson 6, header table: "timestamps" now has a gloss (the sender's clock reading, echoed by the receiver, for a more exact RTT measurement).
- **A18.** Lesson 6, closing: the paragraph now says the first closer ACKs the second FIN, that this last ACK is the one segment nobody acknowledges, that the other side retransmits its FIN on a timeout if the ACK is lost, and that this is why the side that sent the first FIN waits in TIME_WAIT.
- **A19.** Lesson 7, DNS caching: the student is right. The text now says an unseen name costs two round trips (a .com server, then the authoritative server), and one only if the resolver still holds that domain's NS records from an earlier lookup.
- **A20.** Lesson 7, CNAME: the confusing example target `edge.cdc.studio.com` was replaced by a made-up name in another company's domain, `studio.fastcdn.example`, with a sentence saying an alias may point inside the same domain or outside it. (A hidden test of the first programming problem still uses the old name as test data; see the note below.)
- **A21.** Lesson 7, HTTP/2: "stream" and "frame" are now defined for HTTP/2, with a sentence saying these are application-layer words, not Lesson 2's link-layer frames or TCP's byte stream.
- **A22.** Lesson 7, CDN example and practice P4: both now give the total time for a miss ("the rest, which the edge must fetch from the origin, take 100 ms in all"; P4: "takes 120 ms in all"), so the arithmetic in the text and answer is unambiguous. No numbers changed.
- **A23.** The hint is in `data/cs330-code.js`, which I may not edit. The fix is listed below for the coordinator: say to decode each line to a string as it is cut out.
- **A24.** Lesson 7, "HTTP on the wire": the chunked-encoding sentence now explains trailers (extra header lines after the size-0 line, then an empty line). The problem prompt's wording ("skip them, they do not go in the headers dict") is in `data/cs330-code.js` and is listed below.
- **A25.** Lesson 8, ping: added that the 56 data bytes are the payload and the 8-byte ICMP header makes each request and reply 64 bytes (84 with the IP header).
- **A26.** Lesson 8, SYN cookies: added that this is a cryptographic hash, not CS 201's hash-table kind, that the function is public and the secret mixed into its input is what the attacker lacks, and that a guess is right once in 2<sup>24</sup> ≈ 16.8 million tries.
- **A27.** "Digitally signed" is now glossed at its first use (Lesson 4, RPKI), Lesson 7's DNSSEC sentence points back to it, and Lesson 8's TLS paragraph defines a certificate and a certificate authority in two sentences.
- **A28.** Lesson 8, practice P3(b): the question now says each server has one link, to its edge switch, and asks for the number of shortest paths counted as different sequences of switches.
- **A57.** CS 380 is a core course of this same term; the reader was given only two of the four courses. Lesson 8 now says "CS 380, this term's security course, and nothing here depends on having read it", and the glosses added for A26 and A27 make that true.
- **A59.** Fixed in CS 330 by A21: HTTP/2's "frame" is now defined and distinguished from the link-layer frame. (CS 360's stack frame is that course's item.)
- **A60.** Fixed in CS 330 by A1 (the delay is now *t*, flagged as different from the length *d*) and A5 (the switch rule no longer says "segment").

#### Fact-check of the optional lessons

Corrections made:

- **packets, Baran's result.** Old: "such a network kept working with half its switching points destroyed". New: with three or four times the minimum number of links, nearly every surviving switching point could still reach the others even when half were destroyed. Source: RM-3420 (baran64), which reports survivors still connected at redundancy 3 to 4, not an undamaged network.
- **packets, the nuclear-war myth.** Old: "That was Baran's motive, and his reports influenced the design." New: that was the motive of Baran's separate RAND study, which ARPANET's designers learned of only after their plans were under way. Source: isochist (footnote on the "false rumor", and Scantlebury telling Roberts of Baran in 1967).
- **packets, the 1967 conference.** Old: Roberts "adopted packets, and the name". New: he took the word packet from NPL and raised the planned line speed from 2,400 to 50,000 b/s, which is what isochist says.
- **packets, e-mail.** Old: "in 1971 ... Within two years email was most of the network's traffic". New: "around the end of 1971" (isochist dates the software to March 1972; Tomlinson's own account is late 1971) and "quickly became the network's most used application and stayed so for more than a decade" (isochist). The traffic share was not in any listed source.
- **packets, CYCLADES.** Old: "(1972)", "Pouzin called ... a datagram", "The French government stopped funding CYCLADES in favour of one". New: begun in 1971, first demonstrated in 1973; "datagram" is "usually credited to Pouzin"; the money was withdrawn between 1975 and 1978 while the post office built a public X.25 network. Source: russell13 for the dates and funding; the coinage is disputed between secondary sources, so the wording is hedged (key term changed to match).
- **packets, OSI mandates.** Old: "In the late 1980s the governments of the United States and several European countries ordered their departments to buy OSI networking." New: the 1988 US rule for purchases from August 1990, with European governments "just as committed". Source: russell13, which documents only the US mandate.
- **shutdown, Egypt's timing.** Old: "late in the evening of 27 January ... over a period of about twenty minutes". New: a little after 22:00 UTC on the 27th, just after midnight on the 28th in Cairo, over about a quarter of an hour. Source: Renesys's contemporary report (00:34 local time; 22:34 UTC) and press reports citing it.
- **shutdown, Access Now.** The 2025 figures are right and do describe 2025 (313 shutdowns, 52 countries, Myanmar 95, India 65, a record). Reworded "Since 2024 Myanmar ... has recorded more" to give the 2024 figures too (Myanmar 85, India 84), and "a single district for days at a time" to "a single district or state for hours or days". Source: keepiton25 and Access Now's 2024 report page.
- **shutdown, Kashmir.** Old: "a region of several million people ... after about six months". New: "more than 12 million people" and "in late January 2020, after nearly six months". Source: press reports of the restorations (2G on 25 January 2020, 4G on 5 February 2021).
- **shutdown, the UN statements.** Old: the 2022 report "concluded that blanket shutdowns almost never meet the test of proportionality". New, quoting the report: shutdowns "very rarely meet the proportionality test" and blanket shutdowns "can never be justified" (A/HRC/50/55, para. 13). The 2016 resolution's "unequivocally" and "in violation of ... human rights law" were added.
- **shutdown, Anuradha Bhasin.** Holdings confirmed. Added that the Court told the government to review its orders.
- **shutdown, Telenor.** Old: "installing surveillance equipment ... European law ... a new owner with ties to the military". New: switching on interception equipment, European sanctions, and new owners "the larger of which was reported to have ties to the military (it denied them)". Discussion question 3 was reworded to match. Source: Reuters reports of the sale.

Checked and found correct: Baran's 1964 report series and its "message blocks"; Davies in 1965, his choice of "packet" and the NPL network; Taylor, Roberts and Clark's IMPs; BBN and the first IMP at UCLA in September 1969; the "LO" message of 29 October 1969 and four sites by December; RFC 1 in April 1969; X.25 in 1976; OSI begun in 1977 and its model published in 1984; the switch to TCP/IP on 1 January 1983; Berkeley Unix in 1983; the IETF in 1986 and Clark's 1992 quotation; NSFNET and the end of its backbone in 1995; Egypt's BGP withdrawal, about nine-tenths of networks, the one provider left up for four more days, the return on 2 February and Mubarak's resignation nine days later; Vodafone's statement; Iran in November 2019; exam shutdowns; the three-part legal test; the ACM Code quotation; the references to Lessons 1, 4, 7 and 8 and all eight quiz answers.

Could not verify against a listed source, kept because well established elsewhere: Wesley Clark's suggestion of the IMPs, the million dollars Taylor obtained, the "LO" details and Clark's quotation (none is in the six listed sources); the provider-by-provider timing in Egypt (the Dainotti paper is behind a paywall and returned 403, so the timing sentence was loosened to what Renesys's public report supports). The OHCHR press release, the UN resolution page and Indian Kanoon all returned 403; the report itself was read from the UN's PDF, and the judgment was checked against Columbia University's case summary. The lesson contains no cost estimates.

### CS 360 Programming Languages

A29. Lesson 2 now says what a legal renaming is (the binding and every occurrence that refers to it, to a name not already used in the scope) and shows the forbidden case, `(let (x 5) (+ x y))` renamed to `(let (y 5) (+ y y))`, with a pointer that Lesson 3 calls this capture.

A30. Lesson 2 now introduces the example as "suppose Mini had a division operator `/` (it doesn't; its operators are the five in `OPS`)".

A31. The `scope_check` prompt (in `data/cs360-code.js`) now says the messages must match exactly and that the word is always `arguments`, with the example `"f expects 1 arguments, got 0 in main"`.

A32. The `let_star` prompt (in `data/cs360-code.js`) now explains that rejecting a repeated name is a choice made for this problem: nested `let`s still shadow, but within one `let` list the bindings are simultaneous so a repeat has no sensible answer, and `let*` follows the same rule only to keep the problem simple.

A33. Lesson 3's currying paragraph now says what `let add x y = x + y` defines, reads `A -> B` as "a function that takes an A and returns a B", spells out `int -> (int -> int)` in words, and points to Lessons 4, 5 and 6 for the notation and the types.

A34. Lesson 3 now says both theorems are stated without proof and that nothing later depends on them, and gives the intuition for normal order: an order can miss a normal form only by working forever inside an argument that would be discarded, and the leftmost outermost redex is never inside another redex's argument.

A35. Lesson 3 now explains `times`: `n f` is the function "apply f n times", and the numeral `m` applies that function m times.

A36. Lesson 3's Y-combinator problem now defines a fixed point (g v = v, with 0 and 1 as fixed points of squaring), supplies the factorial `g` written with a `self` parameter, and asks for (Y g) 3; the answer works it through to 6. The notes' pointer to the problem now says it uses factorial as its example.

A37. Lesson 4's "Reading the Haskell" paragraph now also explains `--` comments, `take`, `even`, `length` and `error "boom"` (an expression that stops the program if it is ever evaluated).

A38. Lesson 4 now defines "pure" and explains that `print x` evaluates to an action (a description of an effect), that `do` joins actions in the written order, and that only `main` is carried out, which is how the `main = do` block prints in order.

A39. The Lesson 4 quiz question now says "sum type", the term the notes use. (The optional lesson `typehist` used "variant type" too; it now says "sum type" in its table and key terms.)

A40. Lesson 4 now says that no real call can supply an argument of type `Never`, so mypy accepts a call of `assert_never` only on a line it can show is unreachable; `s : Never` in the last case is mypy's way of saying no value gets there, so argument and parameter types match.

A41. Lesson 5 no longer says "leftmost innermost". It now gives the three small-step rules for `+` in Lesson 1's rule notation, says which applies when, and traces `(+ (+ 1 2) (+ 3 4))` → `(+ 3 (+ 3 4))` → `(+ 3 7)` → `10`.

A42. Lesson 5 now explains that a typing derivation is a tree of rule uses, so Lesson 1's structural induction applies to it (one case per typing rule, assuming the claim for the premises' derivations), and shows the (add) case of progress in full.

A43. Lesson 5 now says the `let` step uses Lesson 2's substitution, and that in a closed program the substituted value has no free variables, so Lesson 3's renaming is never needed.

A44. Lesson 6 now defines "type constructor" (something that builds a type from other types, such as `list[…]`, `Sequence[…]` or →) where it is first used, and distinguishes it from Lesson 4's value constructors.

A45. Lesson 6 now defines "commute with map" before the argument: `map` then r gives the same list as r then `map`.

A46. Lesson 6's first statement of generalization now uses the precise condition (a type variable that doesn't also appear in the type of some other variable in scope) and points to "the first detail below", so the two statements are the same rule.

A47. Lesson 6 no longer uses unexplained numbers: the two uses get copies "say `'u → 'u`" and "`'v → 'v`", with a note that in the program they are whatever `fresh` hands out next.

A48. "Monomorphic" is now defined in Lesson 6's notes (a type with no "for all") and in the `hindley_milner` prompt (in `data/cs360-code.js`).

A49. Lesson 6 now gives the reason: a lambda's parameter gets one type variable standing for one unknown type, so accepting the example would mean guessing a "for all" type from the body's uses, and Wells proved in 1994 that no algorithm can do that in general (undecidable in the sense of CS 320 Lesson 8). The Wells attribution (LICS 1994) is from my own knowledge and was not looked up.

A50. Lesson 7 now defines inlining where the word first appears (replacing the call by a copy of the called function's body, which saves the call and lets the body be optimized with its surroundings). Practice P4 comes after that.

A51. Lesson 7 now has a short Python model of assignment through a by-name parameter (`incr_by_name(get_x, set_x)`, run: `x` goes from 10 to 11), which is what Practice P3 needs.

A52. Lesson 7 now glosses macros there: rules that copy the argument's text into the body before the program is compiled.

A53. The notes' interpreter in Lesson 7 now starts with `value = 0`, and the description of `begin` says "(0 if there are none)", so notes and problem agree. Re-ran every Lesson 7 code block; outputs unchanged, and `(begin)` gives 0.

A54. Lesson 8's sentence now explains a weak reference (not counted, so it doesn't keep its target alive) and introduces Rust as "met later in this lesson", with `Rc` as its reference-counted pointer type and `Weak` as its weak pointer type.

A55. Lesson 8's "Reading the Rust" paragraph now explains `fn name(v: T) -> R { … }`, the result as the last expression, `//` comments, and that writing `&b` or `&mut v` in an expression is what creates the shared or mutable borrow.

A56. Lesson 8 now adds one sentence: moving objects while the program runs needs extra machinery we don't cover (compiler-inserted checks called barriers on the program's reads or writes of references, so it never follows an out-of-date address).

A57. The CS 360 part: Lesson 8 now says "CS 380, this term's security course, shows such attacks; nothing in this lesson depends on it". (CS 380 is a same-term core course; the student was given only two of the four. The CS 330 references are that course's.)

A58. Both Lesson 1 mentions now say the CS 365 elective is optional and that nothing in this course assumes it. Nothing in CS 360 does.

A59. No change in CS 360: its only "frame" is the stack frame, introduced in Lesson 4 with a pointer to CS 210 Lesson 6, which the item agrees is defined. The undefined one is CS 330's HTTP/2 frame.

A60. The CS 360 part: "type constructor" is now flagged against Lesson 4's constructors at its first use (A44), and Lesson 6's first use of "substitution" now says it is a mapping from type variables to types, the Lesson 2 and 3 idea applied to types.

#### Fact-check of the optional lessons

Corrections made:

- `typehist`: "Russell's repair, published in 1908" became "first sketched in an appendix to his 1903 book *The Principles of Mathematics* and published in full in 1908" (also in the key term). Source: SEP "Russell's Paradox" and SEP "Type Theory" (Appendix B of Russell 1903; the 1908 article).
- `typehist`: "CS 320 showed that a language in which every program halts can't express every computable function". CS 320 does not state that. Replaced by the claim itself with a three-line diagonal argument and a pointer to the diagonal argument of CS 320 Lesson 8.
- `typehist`: "This is why programmers still call loop counters i, j and k" was too strong a causal claim and is not in the listed sources. Now: the rule followed the mathematical habit of i to n for whole numbers and helped fix i, j, k as loop-counter names.
- `typehist`: "In the 1970s Robin Milner's group at the University of Edinburgh was building a program called LCF" became: Milner wrote LCF at Stanford in 1972, and from about 1973 his Edinburgh group built its successor, Edinburgh LCF, for which ML was the metalanguage (key term adjusted). Source: Gordon, "From LCF to HOL".
- `typehist`: "variant type" became "sum type" (Lesson 4's term), and "abstraction boundary of CS 102" became "abstraction barrier", the term CS 102 uses.
- `whofor`: the Becker paragraph claimed students "stopped reading messages at all and edited at random" and that advice had been "known, and mostly ignored, since the 1970s"; neither could be supported from the abstract. Now it says what the report says: more than half a century of research, messages still hard for novices and in need of improvement, and a set of guidelines from the literature classified by supporting evidence. Source: the paper's abstract as reported by the working group's page and secondary listings (ACM's page refused the fetch).
- `whofor`: Elm's messages were described as saying "what the compiler expected and what it found, and often suggests a fix". The post's own claims are that the error shows the code exactly as written and that every message has a useful hint; reworded to that. Source: the Elm post (30 June 2015, Elm 0.15.1), read from the site's source repository.
- `whofor`: Guo 2018 was said to report "understanding error messages" as a barrier. The abstract lists reading instructional materials, technical communication, reading and writing code, and learning English and programming simultaneously; reworded to that list, and "840 learners" became "840 responses". Source: the paper's PDF from the author's site.
- `whofor`: Dasgupta and Hill: "similar users working in English" became "users from the same countries working in English", in the notes and the quiz choice. That wording comes from a conference listing of what appears to be the same study (ACM's page refused the fetch), so the paper itself was not read.
- `whofor`: "In 2020 Git stopped assuming that a repository's first branch is called master" was wrong: Git 2.28 (July 2020) added the `init.defaultBranch` setting, and `master` remained the fallback. Reworded accordingly; GitHub's switch to `main` for new repositories (October 2020) is kept. Source: GitHub's "Highlights from Git 2.28" and contemporaneous reports.
- `whofor`: "indentation, which the experiments above suggest helps novices who can see" overstated Stefik and Siebert, who did not test indentation; now "which many sighted programmers find makes a program's structure easy to see". "Quorum began as a project to build a language that blind students could use" became "grew out of a project to help blind students learn to program" (Stefik's own account: research with blind programmers from about 2006, the Sodbeans environment, then Quorum).

Checked and found correct: Russell's discovery in 1901 (SEP); Church's calculus from the early 1930s, the Kleene–Rosser inconsistency of 1935, the 1940 simply typed calculus, and that every simply typed term has a normal form (Wadler); Curry 1934, Howard's 1969 notes printed in 1980, Gentzen 1935 (Wadler); Hindley 1969 and Milner 1978, Girard 1972 and Reynolds 1974, and the "discovered twice" remark (Wadler); the `thm` abstract type and ML as LCF's metalanguage (Gordon); Becker plus eleven co-authors, 2019; Stefik and Siebert 2013 (Java and Perl not more accurate than Randomo; Quorum, Python and Ruby more accurate); Guo's 840 responses and 86 countries; Python 3.10 (October 2021) error locations and "Did you mean" hints; PEP 3131 in Python 3.0; bpo-34605 (opened September 2018, "parent" and "worker" among the replacements, Guido van Rossum closing it with three of the four patches merged); the lesson's references to Lessons 3, 4, 5, 6 and 8 and to CS 100 Lesson 3; and all eight quiz answers.

Not verified against a source, left as they were because they are standard and I am confident of them: FORTRAN's I to N rule and 1957 date (the Backus paper was not fetched), Milner's 1991 Turing Award, the dates for Java generics (2004), Rust 1.0 (2015), TypeScript (2012) and Python type hints (2015), Rust's 2016 error redesign (only the post's dated URL was confirmed), and Hedy's translated keywords including Arabic. Section 4 of `whofor` (screen readers and indentation, punctuation, caret lines, block languages) cites no study and none of the lesson's listed sources covers it; the claims are general descriptions, and a search found supporting research (blind programmers reading character by character to find Python indentation levels), but the lesson has no source entry for it.

### CS 370 Introduction to AI and Machine Learning

B1. Lesson 1: the sentence now says uniform-cost search expands every state cheaper than the goal "and here one that costs the same", and explains that D (cost 3 + 5 = 8) ties with G on the heap entry (8, 8, name) and comes out first because its name sorts first.

B2. Lesson 1, proof step 3 rewritten: it takes any other reachable goal t′ "whether or not it has been pushed yet", repeats step 2's construction on a cheapest path to t′ (naming which part of step 2 is reused), notes that t′ itself cannot have been expanded because the search stops at the first goal popped, and concludes g*(t) = f(t) ≤ g*(t′).

B3. Lesson 1, proof step 2: added the missing justification. Along a cheapest path each step has g*(p_(i+1)) = g*(p_i) + c, step 1's inequality needs only a relation of that form plus consistency, so it holds for g* whether or not the search travelled the path; the inequalities are then chained explicitly.

B4. Lesson 2: the AC-3 cost paragraph no longer introduces the unused n. It now says there are 2c arcs, that an arc Z → X is put back only when a value is deleted from X's domain (at most d times), that one check costs O(d²), and multiplies these out to O(cd³).

B5. Lesson 2: the b^(3d/4) figure is now marked as a quoted result from the analysis of randomly ordered trees, given without proof, and "moderate b" is replaced by "branching factors of the size real games have, up to a few tens".

B6. Lesson 2: where Sudoku is introduced, "all different" on nine cells is now defined as a "≠" constraint between each of the 36 pairs. The closing claim was reworded to what the lesson's own AC-3 can do: on the easiest puzzles AC-3 on those pairwise constraints solves the puzzle with no search, and harder puzzles need search too.

B7. Lesson 3: the log-sum-exp formula is now a displayed equation with an explicit sum over "all the classes k", s_c is defined in words, the reason the two sides are equal is stated, and the sport/tech numbers are worked (0.098 and 0.902, matching the table above it).

B8. Lesson 3: "networks shaped like trees" is replaced by a definition (only one route between any two nodes when arrow directions are ignored), with a note that the alarm network qualifies although Alarm has two parents, and an example of an extra arrow that would spoil it.

B9. Lesson 4: the curvature paragraph is split in two. The matrix form of the gradient is now derived on the spot, entry by entry, before it is used, and the subtraction that gives ∇L(θ) = H(θ − θ*) is shown. The parameter order is fixed in one sentence (the code's `w` and `b` are the same three numbers as θ = (b, w₁, w₂), bias first), and the normal-equations section says its A and z are that A and θ.

B10. Lesson 4: the sentence now starts "Now back to the normal equations", names the system AᵀA z = Aᵀy "with the numbers printed two code blocks above", and writes out its first equation, 6b + 480w₁ + 15w₂ = 1195.

B11. Lesson 4, Features: the categorical-features bullet now states the usual practice (with a bias in the model, leave out one category's column, which becomes the baseline) and points to practice problem 3 for the reason.

B12. Lesson 4 now says what λ_k is where it first appears, and Lesson 5's regularization section says that its λ, the regularization strength, has nothing to do with Lesson 4's eigenvalues.

B13. Lesson 5: the hyperparameter bullet now lists k and the learning rate, and mentions λ only as something "the Regularization section below introduces"; the note on the `lam` parameter says in a phrase what regularization is and that at 0 it changes nothing.

B14. Lesson 5: the invertibility argument now shows both parts: z · AᵀAz = (Az) · (Az) = |Az|² (with the one-line reason a matrix crosses a dot product as its transpose), and z · Dz = Σw_j² with no b² because D zeroes the bias entry; then "neither term can be negative, so both are 0".

B15. Lesson 5: the 7-NN sentence now explains the 4/9. Removing a point shifts the majority of the remaining 8 against its own class: each blue point faces 5 reds and 3 blues, and the red at (6, 6) has 4 blues and 3 reds among its 7 nearest, so only the four clustered reds are right. Checked by running leave-one-out on the lesson's data.

B16. Lesson 6: the item is right that the rounded subtraction gives 0.246. The text now says the gain is ≈ 0.247 and shows why: the unrounded values are 0.9403 − 0.6935 = 0.2468.

B17. Lesson 6: added a definition of the regression trees that gradient boosting fits to the residuals (splits scored by reduction in squared error, each leaf predicting the mean of its examples).

B18. Lesson 6: the out-of-bag sentence now says how the ensemble's error is estimated: each training example is classified by a vote of only the trees whose samples missed it (about 37% of them), and the fraction that vote gets wrong is the out-of-bag error.

B19. Lesson 7: added a paragraph after the autograd engine explaining why the recursive `visit` fails on deep chains and how the explicit stack of (node, done) pairs guarantees that a node is appended after all its parents, with the nine lines that replace `visit`. I ran them on the notes' examples and on a chain of 5,000 operations. The problem itself (in cs370-code.js) is unchanged.

B20. Lesson 7: the ReLU bullet now says that at z = 0 there is a corner and no derivative, that programs use 0 there, and that the choice makes no practical difference.

B21. Lesson 7: the claim is now backed by numbers from running the lesson's code: the trained weights of the two hidden units and their outputs on the four inputs (h₁ ≈ −0.62, 0.93, 0.90, 1.00, low only for (0, 0); h₂ ≈ −0.95, −0.40, −0.43, 0.76, high only for (1, 1)).

B22. Lesson 8: the perplexity paragraph now connects the two forms of the loss: Lesson 5's −ln p for label 1 and −ln(1 − p) for label 0 are both −ln of the probability given to the correct answer, and here the correct answer is one of |V| tokens.

B23. Lesson 8: the 5.97 is now worked in full (six probabilities 4/12, 3/15, 1/11, 2/10, 3/15, 1/11, product 1/45,375, average loss 1.787, e^1.787 ≈ 5.97), the 1.71 is shown as the 20th root of 46,656, the 4.62 is stated as the same calculation over the 20 training predictions, and the unsmoothed model's infinite perplexity on the new sentence is noted.

B24. Lesson 8: the transformer paragraph now says what the two-layer network is (Lesson 7's network, same weights at every position, hidden layer four times the vector length, 2,048 for 512 in the original paper) and why layer normalization rescales after standardizing (a learned multiplier and offset per entry, starting at 1 and 0, so that training can choose a different fixed size).

B25. Lesson 8: the RLHF step now writes the loss down, −(r − r̄) × Σ ln P(token), describes it as pretraining's cross-entropy on the sampled response weighted by r − r̄, and says a gradient-descent step on it is what raises or lowers the response's log-probability. It is labelled "the simplest version".

B26. Lesson 8: the promise is removed. The Security bullet now explains prompt injection by its likeness to CS 240 Lesson 8's SQL injection, says the cure there is to send command and data separately, points to CS 380 Lesson 6 only for SQL injection and the related web attacks (which it does cover), and says a language model has no such separation and no complete defence is known.

B27. Optional lesson "symbolic": the sentence no longer claims that Lesson 8 discusses whether the pattern will continue. It now says this is an open question and that Lesson 8 describes the largest systems built on that recipe and the ways they still fail, which it does.

B28. Optional lesson "symbolic", discussion question 2: reworded. It no longer says Lesson 5 "showed" failure on unlike data; it says Lesson 5 tests a classifier on held-out examples of the same kind as its training data, and that such a classifier still returns an answer for an input unlike anything it was trained on.

B29. Optional lesson "oversight": "calibrated" is now defined in place (a score checked against outcomes, so that of the cases scored 0.9 about nine in ten really are matches).

B56. Same fix as B26, made on the CS 370 side: Lesson 8 now promises of CS 380 only what its Lesson 6 contains.

B57. The λ half is fixed as in B12 (Lesson 4 names λ_k as an eigenvalue; Lesson 5 says its λ is unrelated). The "nonce" half belongs to CS 380.

B58. No change in CS 370: the item says the NP-hardness statements (smallest tree, k-means, exact inference) could be accepted on the strength of CS 320, and the cryptographic definitions it objects to are CS 380's.

#### Fact-check of the optional lessons

Corrections made:

- symbolic, Lighthill. Old: "In 1973 the British government's research council asked ... Lighthill to assess the field", with a paraphrase. New: the Science Research Council asked him in 1972 and the report was published in 1973; the paraphrase is replaced by his sentence "In no part of the field have the discoveries made so far produced the major impact that was then promised", and the combinatorial explosion is described in his terms ("failure to recognise the implications of the combinatorial explosion" as a general cause). Source: lighthill73 (the page is dated July 1972).
- symbolic, MYCIN test. Old: "a patient with a serious blood infection ... about 500 rules ... ten difficult cases". New: infections of the blood at first and meningitis later; "several hundred rules"; the 1979 test was on ten cases of meningitis, judged by eight specialists at other institutions, against nine human prescribers (the treating doctors, five Stanford faculty, a fellow, a resident, a student); MYCIN was rated acceptable 65% of the time (52 of 80), the best faculty member 62.5%, the student 30%. Source: Yu et al. 1979 as reprinted in Buchanan and Shortliffe 1984, chapter 31 (the JAMA page itself returned 403). The rule count is given as "several hundred" because sources give 450, 500 and 600.
- symbolic, XCON saving. Old: "about 40 million dollars a year". New: "tens of millions of dollars a year; the figure usually quoted is 40 million". I could not open AIMA's text to confirm its wording, and secondary sources give 25 to 40 million.
- symbolic, Japan. Old: "in 1982 the Japanese government announced a ten-year national project". New: announced in 1981, begun the next year.
- symbolic, B27 and B28 (references to Lessons 8 and 5), as above.
- oversight, Robodebt. Old: payslips "of up to seven years earlier"; "families of several people who took their own lives"; "In 2019"; "It later agreed to a settlement ... covering more than 400,000 people". New: "of years earlier" (I could not confirm seven); "families of people" (no count); "In November 2019"; the settlement is dated 2020 and described as a lawsuit on behalf of about 400,000 people, still "usually put at about 1.8 billion" (announced November 2020 as 1.2 billion, approved June 2021 at 1.872 billion including 751 million in repayments). The 2025 figure of 475 million in further compensation is confirmed.
- oversight, Williams. Old: "An examiner looked at the system's candidates"; "as policy required"; "a line-up of six"; "She picked Williams"; "the paperwork recorded it as an independent identification"; "as CS 100 discussed, face recognition systems have been measured to make more false matches for darker-skinned faces"; "almost all have been Black". New: the state police ran the search and passed the name on as an investigative lead; "as policy required" removed (the ACLU says Detroit had no face recognition policy then); the match was to his expired licence photograph; "a photo line-up"; "The contractor picked Williams"; the warrant request left out the facts that showed the match and line-up were unreliable; CS 100 Lesson 5's Gender Shades is described as what it was (errors on darker-skinned women's faces in systems that analyse faces); and the count is the ACLU's: three known wrongful arrests by Detroit police relying on face recognition, all three Black. The settlement terms now follow the ACLU release (June 2024; no arrest on a face recognition result alone or on a line-up directly following one; no such line-up without independent and reliable evidence; training; audit of cases since 2017). Source: aclu24williams and the ACLU case page.
- oversight, Skitka 1999. Old: "When the aid was right, those who had it did better." Removed: the abstract supports only that people without the aid outperformed those with a very reliable but imperfect one, with omission and commission errors. The aid is now described as monitoring the instruments and recommending actions.
- oversight, Green. Old: "reviewed forty such policies". New: 41. Source: green22 (abstract).

Checked and found correct: the Dartmouth proposal's date, four authors, the Rockefeller Foundation and both quotations (dartmouth55, read through the Stanford HTML copy because the PDF returned 503); Pearl's coining of "Bayesian network" in 1985 and his Turing Award for 2011 (ACM press release; the ACM list page returned 403); Sutton's essay, 2019, "70 years", search and learning; the Robodebt figures of 20,000 cases a year before and 20,000 a week after, the 2016 start, warnings before it began, and the Royal Commission's "crude and cruel mechanism, neither fair nor legal"; Williams's arrest in January 2020, thirty hours, watches, the contractor who had only seen the video, and the detective's remark about the computer (NPR, 24 June 2020); Parasuraman and Manzey's findings (experts and novices, individuals and teams, not prevented by training or instructions); the base-rate arithmetic (50 expected false matches) and all eight quiz answers.

Could not verify against the listed sources and left as written, from standard accounts: Logic Theorist proving 38 of the first 52 theorems and Simon's 1957 predictions; XCON's "more than ten thousand rules" (secondary sources say over 10,000, some 17,500); sales growing "from a few million dollars in 1980 to billions by 1988" (AIMA's sentence, which I could not open); Pearl's 1988 book date (it is the source entry's own date). The Royal Commission report page, JAMA, Sage and Elsevier pages did not load, so their claims were checked through the reprint, abstracts and news reports named above.

### CS 380 Security Fundamentals

- **B30.** Lesson 1 now defines phishing in the paragraph after the risk-ranking output (a message posing as a trusted sender to get a password or run the attacker's program), and it is a key term.
- **B31.** Lesson 2 has a new paragraph after the PRP/PRF definitions that states "indistinguishable" as a game: who the adversary is, what it may query, its computing limit (far fewer than 2^128 steps) and what counts as winning (noticeably better than half).
- **B32.** Lesson 2's CBC section now gives the decryption formula, shows what valid padding looks like (n bytes of value n: 03 03 03, or a full extra block), and walks through how a valid/invalid answer reveals the last byte, then the next, at no more than 256 requests per byte. I checked the procedure by simulating it against a toy block cipher (it recovered a three-block message in 6,078 oracle calls).
- **B33.** Lesson 2 now says what ChaCha20 is (a keystream cipher made from 32-bit additions, rotations and XORs, used like CTR mode) and that Poly1305 computes its tag; Lesson 4's handshake step points back to Lesson 2.
- **B34.** Lesson 3's list is now introduced as "each demanding more of the hash than the one before, because each gives the attacker more freedom", and the birthday section says outright why that makes collision resistance the strongest demand: it is the cheapest to attack (2^(n/2) against 2^n) and so the first to fail, as with MD5 and SHA-1.
- **B35.** Lesson 3 now explains which input is the key: the state. In HMAC the first block hashed is k ⊕ ipad or k ⊕ opad, so the state after it is secret, and every later call is f(secret state, block).
- **B36.** Lesson 3 now gives the reason: SHA-1's break finds collisions and needs the attacker to compute the hash freely, while forging an HMAC tag means predicting a hash that starts from a secret state, on which no attack is known.
- **B37.** Lesson 3's birthday section now derives the small-probability formula k²/(2m) by counting pairs, with a worked number (a million 64-bit values: 2.7 × 10^−8). Practice 1 now asks for a stated threshold (below 10^−12) instead of "negligible", and its answer shows the step (at least 119 bits; 128 bits gives 1.5 × 10^−15; a UUID's 122 bits gives 9 × 10^−14). All numbers were recomputed in Python.
- **B38.** Lesson 3 now gives the number: NIST SP 800-38D allows at most 2^32 messages per key with random nonces, which by the new formula is a repeat chance of 2^−33.
- **B39.** Lesson 4 now says "no known algorithm for ordinary computers" and adds a short parenthesis on quantum computers and why cryptographers say "classical".
- **B40.** Lesson 4 now says what "many" means: the powers must take far too many values to search, with a large prime factor in that count, and need not take all of them. The example states that 5's powers mod 23 take all 22 values and 2's take only 11 (checked in Python).
- **B41.** Lesson 4 defines a cipher suite inline (a named combination of algorithms, with TLS_AES_128_GCM_SHA256 as the example), and a new sentence after the handshake says what the two random values are for.
- **B42.** Lesson 4 now glosses TCP (a reliable, ordered byte stream between two programs) and spells out HTTP over TLS over TCP, with links to CS 330 Lessons 6 and 8 as pointers rather than prerequisites.
- **B43.** Lesson 4 now gives the sizes for a 2048-bit n: Y is 32 bytes, X is 223, together 255 of n's 256 bytes; the real standard's hash value and marker byte leave at most 190 bytes for the message.
- **B44.** Lesson 5's ASLR bullet now explains a position-independent executable (code that addresses itself relative to the current instruction, so it runs wherever it is loaded).
- **B45.** Lesson 5 has a new paragraph after the canary assembly: the canary takes %rbp − 8 to %rbp − 1, GCC puts an array of 16 bytes or more at a multiple of 16, so buf goes to %rbp − 32 and the 8 bytes from %rbp − 16 to %rbp − 9 are padding. The figure caption now says so too. I recompiled the function with GCC 13.3 and `-fstack-protector-strong` to confirm the offsets.
- **B46.** Lesson 5 now explains the chaining: the overflow writes a list of gadget addresses on the stack, and each gadget's `ret` pops the next one; a `popq %rdi; ret` gadget is given as the example.
- **B47.** Lesson 6 now expands DOM and has a short list explaining each JavaScript piece the lesson and practice 2 use (`getElementById`, `innerHTML`, `textContent`, `document.cookie`, `fetch`, `location.search` and `URLSearchParams`). JavaScript is not taught in any earlier course, so the item was right.
- **B48.** Lesson 6's CSRF paragraph no longer says "under the old rules"; it says the browser attaches the cookie as browsers did for every request until the SameSite attribute (the first defense below) let sites stop it.
- **B49.** Lesson 6 has a new section, "Prompt injection", after Content Security Policy: what a language model and a prompt are (glossed, since CS 370 is a same-term course), why instructions and data can't be told apart, and the defenses (least privilege, treating output as untrusted, human confirmation). It is a key term, and the closing note lists it with the other injection attacks. CS 370's pointer is now true.
- **B50.** No change needed.
- **B51.** Lesson 8 now explains IPv4 addresses and CIDR notation before the firewall material, with the rule (the number after the slash is how many leading bits are fixed, so /16 leaves 2^16 addresses, /24 leaves 256, /32 is one address and 0.0.0.0/0 is everything). CIDR notation is a key term.
- **B52.** Lesson 8 now glosses TCP, UDP and ports (with 443, 80, 22 and 5432 named) and says that nothing checks a packet's source address, each with a pointer to the CS 330 lesson. IPsec and WireGuard are now introduced plainly as the two common VPN protocols.
- **B53.** Lesson 8's firewall bullet now shows a three-rule list in the action/protocol/source/port format the practice and programming problems use, and traces two packets through it.
- **B54.** Correct: Lesson 8 never mentions an inventory. The stockpile lesson's sentence now cites what the core lessons do say: Lesson 8's "update promptly" and Lesson 1's advice to shrink the attack surface by turning off what nobody uses.
- **B55.** Lessons 4 and 8 now use the same wording ("CS 330, the networks course taken alongside this one") and neither depends on it: the facts used from CS 330 are glossed in place (B42, B51, B52). One leftover is outside my file: the Lesson 8 programming problem's "If you are also taking CS 330" in `data/cs380-code.js` (see my final message).
- **B56.** Resolved by B49.
- **B57.** (CS 380 part.) Lesson 6's CSP paragraph now says that "nonce" means what it did in Lesson 2, a value used once, and that this one must also be unguessable, which a counter nonce needn't be. The λ half of the item belongs to CS 370.
- **B58.** (CS 380 part.) The new paragraph in Lesson 2 (B31) defines indistinguishability from scratch and says plainly that no earlier course stands behind it: that AES is a PRP is an unproved assumption backed by failed attacks, and the course's cryptography rests on assumptions of that kind. B35 does the same for HMAC's PRF assumption.

#### Fact-check of the optional lessons

Corrections made:

- **sechist, Ware report.** Old: the report said security "would have to be designed into a system from the start, since it could not be added afterwards", and that "no existing system could be trusted". New: its actual conclusions, quoted: security controls are "in itself a system design problem" needing hardware, software, communications, physical, personnel and procedural safeguards together, and contemporary technology could not provide a secure system in an "open environment". The closing line "the Ware report said that security must be designed in from the start" now reads "called security a problem of designing the whole system". Source: ware70 (the report's conclusions; it is marked Confidential).
- **sechist, tiger teams.** Old: "They always got in." New: "They got in with little difficulty", plus the Anderson report's own observation that systems whose security was "added on" or claimed from fixing all known bugs were penetrated. Source: anderson72 ("experienced programmers have had little difficulty in penetrating off-the-shelf systems").
- **sechist, the 1972 overflow.** Old: "overflowing a buffer to overwrite the program's own code". New: a copying routine that didn't check its addresses let a user write over part of the operating system and inject code into it, "the ancestor of the buffer overflow". Source: anderson72 (the monitor's move function "does not check the source and destination addresses properly, permitting portions of the monitor to be overlaid by the user"). The later sentence "The technique that Anderson's study had described" is now "A kind of attack that ...".
- **sechist, Orange Book date.** 1983 kept (first issued 15 August 1983) and "reissued as a department-wide standard in 1985" added in the text and the key term, since the cited edition, tcsec85, is the 1985 one.
- **sechist, Windows NT.** Old: "Windows NT earned a C2 rating in 1995 in a configuration with no network connection." New: names the version, Windows NT 3.5 (with Service Pack 3), rated in 1995 as a standalone machine. Sources: Microsoft Knowledge Base Q137018 and the NT 3.5 evaluation as reported; not in a listed source.
- **sechist, end of the Orange Book.** Old: "retired around 2000". New: it gave way to the Common Criteria around 2000 and was formally cancelled in 2002 (DoD Directive 8500.1, 24 October 2002).
- **sechist, Microsoft's stand-down.** Old: "stopped development of Windows for about two months". New: stopped in February 2002 for what was planned as one month and became about two. Source: contemporary press reports and Microsoft's own later account.
- **stockpile, Brad Smith.** Old: "cruise missiles". New: "Tomahawk missiles", his word. Source: smith17. The quoted words "rather than stockpile, sell, or exploit them" and the 14 May date are correct.
- **stockpile, NHS figures.** Old: "about 19,000 appointments and operations were cancelled". New: "an estimated 19,000 appointments, some of them operations", plus the NAO's count (at least 81 of 236 trusts, about 34%, and nearly 600 GP practices). Source: nao17, which says 6,912 cancellations were identified and over 19,000 estimated. The £92 million is right but is not in nao17 (which says the cost was unknown): it comes from the Department of Health and Social Care's October 2018 progress report, so the sentence now says "In 2018" and what most of the money was for.
- **stockpile, RAND figures.** Old: "about seven years" and "about 6%". New: the report's figures, 6.9 years and about 5.7% found and disclosed by someone else within a year. Source: ablon17.
- **stockpile, B54.** The reference to Lesson 8 advising an inventory is corrected (see B54).

Checked and found correct: the Ware task force's formation in 1967 and Ware's chairmanship (ware70); the Anderson report's date (October 1972), the reference monitor's three requirements, the Trojan horse and the futility of patching (anderson72); Karger and Schell's 1974 Multics evaluation, the compiler trap door and Thompson's credit to it (karger02); Bell and LaPadula 1973, Biba 1977, Saltzer and Schroeder 1975 and that Lesson 1's list is theirs; the Orange Book's classes and its description of D (tcsec85); the Morris worm (November 1988) and CERT; Bugtraq 1993; Phrack 49, 1996; Code Red and Nimda, 2001; the Gates memo's date (15 January 2002), recipients and quotation; Ross Anderson's 2001 argument. For stockpile: MS17-010 on 14 March 2017, covering every supported Windows version, in SMBv1 (ms17010); the Shadow Brokers' appearance in August 2016 and release of EternalBlue on 14 April 2017; the outbreak on 12 May 2017, more than 200,000 computers in about 150 countries (Europol), Marcus Hutchins (22) and the kill switch; the attribution to North Korea; NotPetya, Maersk and the 10 billion dollar estimate; the VEP charter's date (15 November 2017), its board's membership (intelligence agencies together with Homeland Security, Commerce, Treasury, State, Energy, Justice and OMB, with the NSA as secretariat) and its factors (vep17); the "about nine in ten" claim (NSA 2015, White House 2017); broker price lists of 2 to 2.5 million dollars (Zerodium, 2019); NSO's listing in November 2021; the ACM Code's wording. Quiz answers in both lessons match the text, and each "Lesson N" reference matches what that lesson says.

Could not verify from the listed source: wired.com (gates02) refused the fetch, so the Gates quotation was confirmed from other press reports of the memo instead. The statements that the NSA warned Microsoft before the leak and that the March 2017 fix carried no credit rest on press reporting; the lesson already words the first as "widely reported", and I left both. The declassification of the Ware report in the mid-1970s is from memory; the text now says only that it was classified Confidential and not public "for several years".

### CS 365 Compilers (an elective)

C1. Lesson 1 (Maximal munch) now says why `x ++ ++ + y` fails: the second `++` would have to increment the result of `x++`, which is a value, not a variable.

C2. Lesson 1's key term "Lexer generator" now lists re2c with lex and flex, matching the notes, so it is clearly the same kind of tool.

C3. Lesson 2's grammar legend now says that BINOP stands for any one of the binary operators in the precedence table and that `--` begins a comment.

C4. Lesson 2 (FIRST sets and LL(1)) now explains that the two `primary` alternatives beginning with NAME are not a second LL(2) case: they share their whole first symbol, so the parser consumes the name and tests one token, which is the factored rule NAME ('(' … ')')? and is LL(1).

C5. Lesson 2 now works out FOLLOW(T) = {+, ), eof} step by step (the first use of the "β is nullable" rule with a non-empty β), then FOLLOW(T′) = FOLLOW(T), and says why F needs no FOLLOW check. The sets were checked against the first_follow reference solution.

C6. Lesson 2 now says that "binding power" is Pratt's name for the precedence number.

C7. Lesson 2 now describes Crafting Interpreters as Robert Nystrom's textbook, listed in the lesson's sources, and no longer uses "bytecode compiler" before Lesson 4 introduces bytecode.

C8. Lesson 2's LR paragraph now traces a shift-reduce parse of `1 + 2` with E → E + num | num, names the two moves (shift, reduce), and says why reading before deciding makes left recursion harmless.

C9. Lesson 2 (Syntax errors) now gives the exact skipping rule: starting with the offending token, stop just after a `;` or just before a `}` or a statement keyword, so an offending keyword skips nothing and an offending `;` skips only itself. Practice problem 4's answer now applies that rule to both mistakes explicitly.

C10. The first_follow problem's prompt now says that the end of input, which the notes call eof, is written "$" there, its usual textbook symbol (edit in data/cs365-code.js, prompt only).

C11. Lesson 3 (Resolving names to slots) has a new paragraph: in a full compiler checking and resolving are one walk with one scope stack; here they are shown as two separate pieces that both take the parser's tree with ("var", name) nodes, each with its own scope stack, and neither reads the other's output.

C12. Lesson 3's symbol-table sentence now says "its type and, once the resolver described below has numbered it, its storage slot", and the new paragraph (C11) says a full compiler's table entry holds both while this lesson's two pieces hold one each.

C13. The type_checker prompt now says that calls are checked against the first definition's signature, and that every function, a repeated one included, is still checked with its own parameters and its own result type for its return statements. This is what the reference solution does (edit in data/cs365-code.js, prompt only).

C14. Lesson 4 (Short-circuit operators) no longer calls `||` a "mirror image". It says the VM has no jump-if-non-zero, so the code still uses jumpz with the two outcomes laid out in the other order, and points to practice problem 2, which works it out.

C15. Lesson 4 (Compiling whole programs) now promises only the factorial listing, which is what follows; the later sentence about gcd's `alloc 1` now says "Lesson 1's gcd".

C16. The student is right that `patch` would have dropped a call's argument count. `CodeGen.patch` in Lesson 4 now keeps any fields after the target, and its comment says it serves calls as well as jumps. All of the lesson's listings were rerun and are unchanged.

C17. The Python-bytecode sidebar in Lesson 4 now says the function's `def` line is line 3 of a file and its body line 4, which is what the listing's left column shows.

C18. The same sidebar now explains RESUME: it computes nothing and marks the function's entry for the interpreter's own tracing and debugging checks.

C19. Lesson 5's TAC table now writes the neg/not results as `d`, and the folding example is `y = 4 * 2` becomes `y = 8`, so no temporary or result is called `t`.

C20. Lesson 5 (Three-address code) now shows what a call would be, ("call", "v1", "f", ["a", 2]) written `v1 = call f(a, 2)`, says it reads its arguments, writes its result and is never deleted, and states that the lesson's code and problems leave calls out. Lesson 6 says how a call reaches RISC-V (see C29).

C21. Lesson 5 now says that `Lower`, like Lesson 4's `CodeGen`, takes the parser's tree and uses names as TAC variables, so it is right only without shadowing, and that a full compiler first renames each declaration apart (for example `x_2` for the x in slot 2).

C22. Lesson 5's sentence now begins "The unfolded q = 8 / 0 that ended the first example shows the rule", instead of "That last line".

C23. The student's count is right. Lesson 5 now says there are 2b sets (an in and an out per block) of at most v variables, so at most 2bv additions.

C24. Lesson 5 now gives each of the two other analyses a full sentence: what reaching definitions asks and that "forward" means a block's in set comes from its predecessors' out sets, and what available expressions asks.

C25. Lesson 5's notes now say that the second programming problem refines the keep-every-division rule (a dead division by a non-zero constant can't fail). The dead_code prompt's double negative is rewritten with examples (`x = a / 2` is deleted; `x = a / b` and `x = a / 0` are kept) and says how it differs from the notes' `remove_dead` (prompt edit in data/cs365-code.js).

C26. Practice problem 4 of Lesson 5 now asks "Which instructions, if any, are deleted? ... what would the walk delete if the division could be removed?", which matches its answer (nothing is deleted) and drops the misleading "second round".

C27. The dead_code prompt now states that empty code gives ([], {}, {}) and that a label right after a jump or return starts the next block directly, with no empty unnamed block between. Both were confirmed by running the reference solution (prompt edit in data/cs365-code.js).

C28. Lesson 6's spilling paragraph now says that spill code needs two instructions Lesson 5's table lacked, `c1 = load c` and `store c`, and the paragraph after `select` says they become lw and sw on the variable's stack slot (for example `lw t0, 8(sp)`), which `select` leaves out.

C29. `select` in Lesson 6 now has a case for neg and not (`neg d, a` and `seqz d, a`, run and checked). A new paragraph says what `select` covers and how the omitted print and call instructions are translated (arguments to a0, a1; `call f`; result from a0).

C30. Lesson 6 now introduces `mv rd, rs` (a register copy, `addi rd, rs, 0`) and `neg rd, rs` before the code that uses them.

C31. Lesson 6's linear-scan sentence now defines a live range: from the first instruction where the variable is live to the last.

C32. The contradiction is removed. Lesson 6 now says Lesson 5's lowering avoided most copies, but a full compiler makes many more, for example moving arguments into and results out of the registers a call fixes.

C33. Lesson 6 now says how precoloured vertices take part: never removed in simplify, never spilled, they stay in the graph counting toward neighbours' degrees, and select treats their colours as taken.

C34. Lesson 6 now glosses "prologue" as the instructions at the start of a function that set up its stack frame.

C35. Lesson 6's SSA item now shows a φ instruction: `x3 = φ(x1, x2)` at a join sets x3 to x1 or x2 according to the path taken.

C36. Lesson 6's select step now names the idea: pushing the candidate and deciding only in select is "optimistic" spilling, added to Chaitin's allocator by Briggs and colleagues in 1989. The problem's wording now refers to something the notes define.

C37. The graph_coloring prompt now states that the tests always have k ≥ 1, so a vertex chosen as a spill candidate has at least k neighbours left and the division is never by zero (prompt edit in data/cs365-code.js).

C38. The history lesson now says "the lexer of Lesson 1", not "scanner".

C39. The history lesson now explains a shift/reduce conflict in place (a state where the table can't tell whether to push the next token or replace a right-hand side by its variable) and ties it to Lesson 2's new LR example.

C40. The history lesson now glosses both terms: generalized LR follows both choices side by side where the table has a conflict, and an incremental parser re-parses only the part of the file that changed.

C41. The ethics lesson no longer speaks of CS 370 Lesson 5 in the past tense. It defines overfitting in place, cites MATH 230 Lesson 8 (a Year 2 course every student has taken, where the term was introduced), and gives CS 370 Lesson 5 only as a pointer, with the remedy stated in full.

C42. Same change as C41: nothing in the lesson now depends on having read a same-term course.

C43. Lesson 2's grammar legend now says that NAME, NUM and EOF are the token kinds name, num and eof from Lesson 1, and the first_follow prompt says that "$" is the same end-of-input marker (C10).

C44. Each lesson now states which tree its code takes: Lesson 3's new paragraph (C11), Lesson 4's existing one, and Lesson 5's new sentence about `Lower` (C21). The resolved ("local", slot) tree is described as what a full compiler would pass on, and the text is now open that the lessons' short code takes the parser's tree.

C45. Lesson 1 now says the second back end is shown on single functions and that only the bytecode route is carried through for whole programs with calls. Lesson 5 shows the call instruction (C20), and Lesson 6 adds neg/not to `select` and says how print, calls, load and store are translated (C28, C29).

#### Fact-check of the optional lessons

Corrections made in `parsehist`:

- Old: 1960s computers "executed some tens of thousands of instructions a second". New: "at most a few hundred thousand" (machines such as the IBM 7090 were faster than the old wording said; from general knowledge, no listed source gives a figure).
- Old: lex "generates the scanner". New: lex, "written by Mike Lesk", generates the lexer; added that Johnson's yacc report is dated 1975. Source: yacc75 (names Lesk and Lex; LALR(1); actions in C; "shift / reduce conflict").
- Old: "The C compiler itself was rebuilt around a yacc grammar." New: "Johnson's own Portable C Compiler, which became the standard C compiler on Unix, was built around a yacc grammar." Ritchie's original compiler was not converted; the yacc-based one was a new compiler.
- Old: the dragon book's knight's "lance bears the words LALR parser generator". New: "among the knight's weapons is one labelled". I could not view the cover and the editions differ, so the claim no longer names the weapon.
- Old: GCC replaced "its C parser two years later". New: "its Bison-based C parser in version 4.1 (2006)". Source: gcc.gnu.org/gcc-4.1/changes.html ("The old Bison-based C and Objective-C parser has been replaced by a new, faster hand-written recursive-descent parser"). The 3.4 claim is confirmed by gcc34.
- Old: Go's parser converted "in 2016". New: "in Go 1.6 (2016)". Source: go.dev/doc/go1.6 ("the parser is now hand-written instead of generated from yacc").
- Old: Python "From its beginning in 1990". New: "From its beginning, around 1990" (pep617 says only "Thirty years ago").
- Old: memoization "keeps the running time proportional to the input's length". New: memoization "(called packrat parsing) keeps the backing up from taking exponential time", which is what pep617 says.
- Old: the match statement "which the old one could not have parsed". New: explains why (match is a keyword only where a statement begins). pep617 does not mention match; the claim rests on PEP 622/634, which are not listed sources.
- Old: ambiguity is "a question that CS 320 showed is undecidable in general", and running a tool is "the surest way to find out that it is ambiguous". New: no algorithm decides ambiguity (undecidable in the sense of CS 320 Lesson 8), but a grammar a tool accepts without conflicts is certainly unambiguous. CS 320 never states that ambiguity is undecidable, and a conflict does not prove ambiguity.
- "mentioned in a sentence" became "mentioned briefly", because Lesson 2's LR paragraph is now longer. "about a tenth the size" became "roughly a tenth".

Corrections made in `benchgame`:

- Old: the cache reference was "CS 230 Lesson 7" (which is Virtual memory). New: "CS 210 Lesson 7" (Caches and the memory hierarchy).
- Old: "a compiler appeared that rearranged its loops". New: vendors ran matrix300 "through an optimizing preprocessor"; added that SPEC dropped it "in 1992". Source: web search (Microprocessor Report retrospective and course notes: the KAP preprocessor, gains of five to ten times, removed in SPEC92). No listed source covers this.
- Old: "In February 2024 SPEC attached a notice to more than 2,600 published results ... declaring them no longer valid for comparison", aimed at "one particular benchmark program". New: "Early in 2024", the 2,600 attributed to press counts, SPEC "would publish no more results that used the optimization", the benchmark named (xalancbmk), and the notice quoted. Source: spec24 (text extracted from the PDF: "performing a compilation that specifically improves the performance of the 523.xalancbmk_r / 623.xalancbmk_s benchmarks using a priori knowledge of the SPEC code and dataset to perform a transformation that has narrow applicability"; "SPEC will no longer publish results using this optimization"; the PDF is dated 29 January 2024; the compiler is Intel oneAPI DPC++/C++ 2023.0).
- Old: SPEC's rules say an optimization "may not rely on recognizing a benchmark, by its name or by the particular shape of its code". New: wording taken from specrules rule 1.4 (correct code and better performance "for a class of programs larger than" the suite; generally available, documented, supported; "unwanted benchmark-specific optimizations") and rule 2.2.1 (benchmark file, variable and subroutine names may not be used in compiler options).
- Old: "In 2010 ... Intel agreed to stop representing that its compiler's output performed equally on other makers' chips, and to state clearly that the compiler might not optimize to the same degree". New: "In August 2010 ... Intel agreed not to deceive computer makers about the performance of other makers' processors, and to disclose that its compilers may apply optimizations on Intel processors that they don't apply on others." Source: ftcintel10 and the FTC's letters on Section VII of the order.
- Old: "Two Volkswagen models emitted up to 35 times the legal limit". New: one of the two emitted up to 35 times (the ICCT's press statement: Jetta 15 to 35 times, Passat 5 to 20 times). thompson14's page returned HTTP 403, so this was confirmed by search.
- Old: "About 11 million cars worldwide carried it." New: adds "by Volkswagen's own count, some 590,000 of them in the United States" (590,000 from epavw15; 11 million is Volkswagen's September 2015 statement, not in a listed source).
- Old: cost "more than 30 billion euros". New: "more than 30 billion dollars" (press reports found: over $33 billion).
- Old: phones ran "at a speed and temperature that it never allowed for ordinary apps". New: "at speeds that it did not allow ordinary apps" (the 2013 Samsung reports support the speed claim only).
- C41/C42 overfitting gloss, described above.

Checked and found correct: Knuth 1965 and the paper's title; DeRemer's LALR, MIT thesis, 1969; Lewis and Stearns 1968; Earley 1968; yacc by Stephen Johnson at Bell Labs, "yet another compiler-compiler", LALR(1), C actions; Bison 1985; Aho and Ullman 1977 and the 2020 Turing Award; GCC 3.4 C++ parser (gcc34, quoted); Clang hand-written; Python's LL(1) generator by van Rossum and its workarounds, PEG parser in 3.9, Ford 2004, left-to-right ordered choice (pep617); Pratt 1973; the references to Lessons 1, 2, 3 and 5 and to CS 320 Lessons 5 and 6; SPEC founded 1988 and the reporting rule (specrules rule 4); the 2001 Quake/"quack" driver case and the 2003 Futuremark audit; the 2013 phone case; EPA's notice of September 2015 and its description of the defeat device (epavw15); prison sentences (Schmidt and Liang in the US, two more in Germany in 2025); the "acoustic condition" label (contag17, from memory of the paper: the DOI page was not fetched); both lessons' quiz answers.

Could not verify against a listed source, and handled as stated: the dragon-book cover (claim weakened); the matrix300 story, the Quake, Futuremark and phone cases, Goodhart's law, Volkswagen's 11 million, cost and prison sentences (all confirmed by web search or well established, but no listed source covers them; source entries are suggested in my final message); the detail that the Nvidia driver skipped drawing parts of the scene off the camera's path (the audit itself is confirmed, this detail is from memory and was kept).

