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
