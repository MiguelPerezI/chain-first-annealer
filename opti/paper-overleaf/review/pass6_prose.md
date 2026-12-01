# Pass 6: generic AI prose

Paper: `review/paper.numbered.txt` ("Explicit covers and rigid obstructions for simplicial complexity: from spheres to surfaces"). Line numbers refer to that file.

## Overall verdict

Most of the paper is dense, specific technical prose, and nearly every sentence carries a number, a definition or a pointer. The generated-sounding passages cluster in four places:

1. the Concluding remarks (lines 911-932);
2. the evaluative codas that close data paragraphs (Sections 3, 6, 7, 10);
3. the four italic-led "remarks" in Section 10 (lines 853-866);
4. the framing that presents the paper as a story ("the stalls had posed a question", "the method is blind", "it is right to stall").

Several of these codas also overstate what the data show (A4, A8, A9, A14). That makes them more than a style issue.

I checked for stock contrasts ("not just X, but Y") and found none to flag. The contrasts at 274 ("$\rho$ is combinatorial, not a homotopy invariant"), 301 ("authors' runs, not measurements of \cite{OLGB21}"), 302-303 ("only failure, never a graded distance to success") and 443 ("recorded observations, not controlled comparisons") are real contrasts that carry information. I also left alone the ordinary hype-free roadmap sentences (e.g. 150-152).

---

## Section A: specific spans

Severity: **H** = the span is empty and also overclaims or contradicts the paper; **M** = no information, cut or tighten; **L** = minor polish.

### A1 (M). Aphorism opening the conclusion, line 911-912
> "The expensive object turned out to be the wrong object twice, and the missing object once."

- **Problem.** The sentence is a riddle that the next three sentences decode. Two of its referents are never named: which object was "expensive", and which two were "wrong".
- **Lost by cutting:** nothing.
- **Recommendation:** delete.

### A2 (M). Narrative recap with a semicolon chain, lines 912-917
> "The randomised greedy hunts chains one facet at a time; the annealer hunts whole systems and solves the classical targets in seconds to hours; its plateaus pointed to the star cover, which makes the first move search-free. What was missing was a lower bound that does not depend on chain length. Rigid subcomplexes supply it, and they answer the question the stalls had posed."

- **Problem.** This is a lab-notebook chronology ("pointed to", "What was missing", "the question the stalls had posed") of results already stated in the abstract (55-80) and the introduction (113-144).
  - "the classical targets" is vague.
  - "the question the stalls had posed" never names the question.
- **Lost by cutting:** only the historical claim that the plateaus led to the star cover, which no mathematical statement needs.
- **Rewrite, if any recap is kept:**
  > "The randomised greedy of \cite{OLGB21} grows domains one facet at a time; the annealer evolves whole systems of chains and covers the spheres $S^1,\dots,S^6$, the wedge and the cube boundary in seconds to hours, and the star cover gives a first cover without search. Rigid subcomplexes give lower bounds independent of chain length and decide which stalls of Section~\ref{sec:stall} are obstructions."

### A3 (H). "it is right to stall" and "how close ... to what can be proved", lines 921-923
> "Where it stalls with every door rigid-closed, it is right to stall, and the floors show how close the certified values are to what can be proved."

- **Problem: "it is right to stall" overclaims.** Line 733 says that for rigid-closed states "only a re-partition of the domains can continue". So a stall is "right" only for extensions of the fixed partition, not for the search as a whole.
- **Problem: "every door rigid-closed" is literally false for most of those states.** Table 6 gives 54/56, 200/202, 27/28 and 41/42 dead facets.
- **Problem: the floors are what has been proved, not a gauge of "what can be proved".**
- **Lost by cutting:** the observation that a dead facet blocks any extension of the state. That observation is already made at 665-667.
- **Rewrite:**
  > "On the rigid-closed states of Table~\ref{tab:audit} some uncovered facet is dead, so none of them extends to a cover without first losing covered facets; Table~\ref{tab:surfaces} lists the remaining gaps between floor and certified value."

### A4 (M/H). "the property shared ... is minimality", and the "resolution effect", lines 925-932
> "The property shared by the odd spheres and the stalling surfaces is minimality: the identity is contiguous only to itself, so every graph $\Gamma_w$ is rigid. What separates them from $S^2$ is ..."
> "... so the level-$0$ excess on these complexes is a resolution effect: the facets of $K\times K$ are too coarse to separate pieces that topology also forbids."

- **Problem: the first sentence frames minimality as distinguishing, but it does not distinguish.** By lines 533-536 minimality holds for every closed surface and every $\partial\Delta^{n+1}$, including the even spheres, the cube and the icosahedron. The second sentence carries the actual distinction.
- **Same framing in the introduction.** Lines 137-139 say the second source "shows that the odd spheres and the surfaces share one combinatorial property". The theorem does not show this: it is the theorem's hypothesis, checked by an elementary remark.
- **Problem: "resolution effect" is undefined.** "too coarse to separate pieces that topology also forbids" is not a statement a reader can check.
- **Rewrite of the first two sentences:**
  > "Minimality (the identity is contiguous only to itself) makes every graph $\Gamma_w$ rigid, on every closed surface and every $\partial\Delta^{n+1}$. What separates the odd spheres and the stalling surfaces from $S^2$ is that the colouring number of their small rigid pieces exceeds $\TC+1$, while on the icosahedron no rigid short cycle exists and the graph family is avoidable by two classes."
- **Rewrite of the introduction (137-139):**
  > "... that prove $\SCst(\partial\Delta^{n+1})=2$ for $n=3,5,7,9$; its hypothesis, minimality in the sense of Barmak and Minian \cite{BM12}, holds on every closed surface and every simplex boundary."
- **On "resolution effect":** either state precisely what it means, or cut the clause after "homotopically rigid". See also side note S3: the premise may conflict with lines 519-520.

### A5 (M). "Prediction became quantitative", lines 859-862
> "\emph{Prediction became quantitative}: rectangle arithmetic predicted the two-chain plateaus $460=23\cdot20$ on $\partial\Delta^4$ and $2380=34\cdot70$ on $\partial\Delta^5$, both observed, and Theorem~\ref{thm:maximal} now explains why rectangle-shaped fronts freeze."

- **Problem.** The italic lead-in is a slogan. "Rectangle arithmetic" is undefined: the only definition nearby is the caption at 415-416, "the coverage of the best two rectangles".
- **Problem.** The last clause is the third statement of the same point (304-306, 692-695).
- **Lost by cutting the lead-in and the last clause:** nothing.
- **Rewrite:**
  > "\emph{Two-chain plateaus.} The coverage of the best two rectangles predicts the plateaus $460=23\cdot20$ on $\partial\Delta^4$ and $2380=34\cdot70$ on $\partial\Delta^5$, both observed."

### A6 (L). "Where the method is blind.", line 863
- **Problem.** A metaphorical lead-in. The sentence it introduces is informative.
- **Rewrite of the lead-in:** "\emph{No gain over $\TC$.}"

### A7 (H). The theorem named as a "trap", and the "strict local maximum", lines 692-698
> "Theorem~\ref{thm:maximal} is the \emph{product-family trap}: ... The hemi-icosahedron plateau ... is therefore a strict local maximum of coverage under all single-chain moves."

- **Problem: a theorem is not a trap.** The coinage presents the result as a story.
- **Problem: "therefore" overclaims.** Maximality says no facet can be *added* to $D(v,w)$. It does not exclude a single-chain move that replaces a rectangle domain by a different domain of larger total coverage (side note S4).
- **Lost by cutting the coinage:** nothing. The named phrase is never used again.
- **Rewrite:**
  > "Theorem~\ref{thm:maximal} explains why the annealer gets stuck there: the rectangle chains $\pi_1\sim c_v\sim\pi_2$ carry no defect penalty, so the annealer is drawn to the rectangle family, and from a rectangle no single-chain move of any width can add a facet without losing one."
- **The last sentence:** keep "strict local maximum" only if the authors can justify it beyond maximality; otherwise weaken it to "a state that no single-chain move extends".

### A8 (H). "dead end of any search" and "settles what the annealer could not", lines 731-736
> "the state is a dead end of any search, and only a re-partition of the domains can continue." / "... the doors are \emph{open}: no known obstruction forbids the extension, and the exact method of the next section settles what the annealer could not."

- **Problem: the first clause contradicts itself.** A search that re-partitions is still a search.
- **Problem: the second claim is unsupported for one of the three cases.** The exact completion succeeds on the icosahedron and the Möbius 149-states, but on `hemi_dodeca_k6_v2` it returns "none (doors in four domains)" (line 713).
- **Rewrite:**
  > "On the hemi-icosahedron, the hemicube, the Klein bottle and $\partial\Delta^4$ the states are \emph{rigid-closed}: all but at most two uncovered facets are dead, closed by a hollow triangle or a rigid sphere, so no state extends without first losing covered facets. On the icosahedron, the hemi-dodecahedron and the M\"obius $149$-states the doors are \emph{open}: no known obstruction forbids the extension. The exact completion of Section~\ref{sec:exact} succeeds on the icosahedron and the M\"obius states and finds none on the hemi-dodecahedron."

### A9 (M). "In retrospect", lines 304-306
> "In retrospect, Theorem~\ref{thm:maximal} below shows that on several surfaces a rectangle-shaped front \emph{cannot} be extended by any facet at all."

- **Problem: narrative phrasing**, plus inflation ("several" for three; "at all").
- **Problem: the sentence links mismatched evidence.** The runs just described are on $\partial\Delta^3$ and froze at *near*-rectangles. Theorem 6.1 concerns exact star rectangles on three other complexes.
- **Lost by tightening:** nothing. The forward pointer is kept.
- **Rewrite:**
  > "Theorem~\ref{thm:maximal} below shows that on three surfaces every star rectangle is a maximal domain."

### A10 (M). Colon-chained, narrative paragraph, lines 434-442
> "The cold first cover was the stage that did not scale ($2$\,h on the Klein bottle; cold runs ... ended without a cover); the star cover replaces it: the hemi-dodecahedron star-seeded at $k=14$ covered in $6689$\,s where ..., and the icosahedron descended ... (the $k=5$ rung after ...)."

- **Problem.** One sentence carries two semicolons, a colon, and two parentheticals, one of which nests a semicolon. "the stage that did not scale" is lab-notebook phrasing.
- **Rewrite (all numbers unchanged):**
  > "Cold first covers were slow: $2$\,h on the Klein bottle, and cold runs on the hemi-octahedron and hemi-dodecahedron ended without a cover. Star seeding removes this step. The hemi-dodecahedron star-seeded at $k=14$ covered in $6689$\,s, where cold runs at $k=15,20,30$ had not after $3521$, $14673$ and $2863$\,s. The icosahedron descended from the $24$-domain star cover to a verified $5$-domain cover in $17.9$\,h of rungs, every rung from $k=23$ to $k=5$ closing (the $k=5$ rung after a warm continuation of a $2395/2400$ stall)."

### A11 (M). "closes exactly where a lower bound rises to meet it", lines 285-289
> "The gap between $\rho-1$ and $\SCst$ is the restriction to product-shaped domains with constant chains; it is large on sparse complexes (...) and closes exactly where a lower bound rises to meet it (even spheres)."

- **Problem: rhetorical phrasing.** Also, "the gap is the restriction" is a category error: the gap is caused by the restriction.
- **Problem: "exactly" is also incomplete** (side note S2).
- **Rewrite:**
  > "The gap between $\rho-1$ and $\SCst$ comes from restricting to product-shaped domains with constant chains; it is large on sparse complexes (cube $7$ against $2$, icosahedron $23$ against at most $3$) and zero on the even spheres."
- **Optionally add:** "and on $\partial\Delta^{n+1}$ for $n=3,5,7,9$ (Theorem~\ref{thm:floors})".

### A12 (H). Self-assessment claims the paper does not support, lines 80-81 and 146-150
> "Every cover reported is verified link by link by an auditor sharing no code with the search." (abstract)
> "Three kinds of statement appear and are never conflated: \emph{audited certificates} (explicit covers, re-checked by an independent program), ..."

- **Problem: the abstract claim is contradicted by the paper.** Lines 886-887 say "The hemicube, hemi-octahedron and hemi-dodecahedron covers pass only the internal verifier", and Table 8 marks them "internal".
- **Problem: "never conflated" is not quite true.** Theorem 5.5 states "$4\le\SCst(\text{hemicube})\le6$" alongside the audited results, but its upper bound rests on `hemicube_k7`, which has internal verification only (line 833).
- **Rewrite of the abstract sentence:**
  > "Every cover reported except those of the hemicube, hemi-octahedron and hemi-dodecahedron is verified link by link by an auditor sharing no code with the search; those three pass the search's own verifier."
- **Rewrite of line 146:** "We distinguish three kinds of statement: ...". Then mark the hemicube upper bound in Theorem 5.5 as internally verified.

### A13 (M). Unexplained gloss on a result, lines 767-770
> "... was thus one chain away from completion; the completing chain re-routes the whole domain and is not reachable by the local proposals, each of which is uphill."

- **Problem.** "re-routes the whole domain" is vague. "each of which is uphill" is presented as fact, but no measurement is reported.
- **Lost by cutting the second clause:** an explanation the paper does not back up.
- **Rewrite:**
  > "... was thus one chain away from completion: replacing one chain completes the cover."
- **Optionally add, if measured:** "the new chain differs from the old at $N$ grid points, and every single-position proposal from the stalled state raises $E$".

### A14 (L). Chronological framing of Section 9, line 799
> "Before the rigid-sphere argument we attacked $\partial\Delta^4$ at $k=2$ with a direct CP-SAT model ..."

- **Problem: lab-notebook ordering.** The order in which the authors worked is not mathematical content.
- **Rewrite:**
  > "A direct CP-SAT model (\texttt{paper-overleaf/paper/scs\_sat.py}) treats $\partial\Delta^4$ at $k=2$: ..."
- **What to keep:** the later sentence "Theorem~\ref{thm:floors} now gives the unconditional statement" (809-813) carries information. Keep it.

### A15 (L). Vague novelty claim, lines 104-105
> "almost nothing was known about it beyond the circle and the wedge of two circles \cite{OLGB21}."

- **Problem.** "Almost nothing" is vague. It also ignores the authors' own Möbius note \cite{PM26}, cited at line 654.
- **Rewrite:**
  > "the only level-$0$ values previously computed were those of the circle and the wedge of two circles \cite{OLGB21}, and the M\"obius band \cite{PM26}."
- **Caveat:** adjust this to the literature the authors actually know.

### A16 (L). Small empty codas and restatements

| Line | Span | Action |
|---|---|---|
| 244 | "Exactness matters: greedy needs $27$ rectangles on the icosahedron against $24$." | Rewrite as "Greedy needs $27$ rectangles on the icosahedron against the optimum $24$." |
| 324-325 | "the graded signal the greedy lacks" | Cut. It repeats 302-303, and nothing is lost. |
| 426-427 | "No cover below $\rho=36$ is known; the star bound $\SCst\le35$ stands." | The second clause restates the first. Use "No cover below $\rho=36$ is known, so the star bound $\SCst\le35$ is the best." |
| 855-856 | "the level-$0$ gap being genuine and chain-length-free" | "Genuine" adds nothing. Use "a chain-length-free level-$0$ gap". |
| 913 | "the classical targets" | Name them (see A2). |
| 917 | "The annealer is weak in two precise ways" | "precise" is emphasis only. Use "The annealer has two limitations:". |

### A17 (M). Undefined metaphor "door", lines 713, 720, 731, 734, 765, 918, 921
> "Door audit of the stalled states" (720); "(almost) every door is shut by a hollow triangle" (731); "doors in four domains" (713)

- **Problem.** "Door" is used as a technical term but never defined. The defined notion is a *dead* facet (665). Line 713 implies a door is a (domain, facet) pair, while 731 implies a door is a facet.
- **Recommendation:** at 665, add a definition, e.g. "a pair $(D_j,f)$ is a \emph{door} if $D_j\cup\{f\}$ contains no member of the family; $f$ is dead iff it has no door". Alternatively, replace every use of "door" with the defined term.
- **Also:** the section title "Anatomy of a stall" (661) and "dissect every stalled state" (140) are mild metaphors. Consider "Stalled states" and "analyse".

---

## Section B: document-level patterns

### B1. A "This means ..." paraphrase after every result: **None found as a pattern.**

Most results are followed by the next definition or by a paragraph with new data. Only three post-result glosses exist, and each is treated in Section A:

- 691-698 ("is therefore a strict local maximum", A7);
- 767-770 ("was thus one chain away", A13);
- 930-932 ("so the level-0 excess ... is a resolution effect", A4).

The paragraph after Theorem 5.5 (651-659) is not a paraphrase. It states what is new relative to \cite{PM26} and to Section 9.

### B2. One repeated paragraph shape: data body, then an evaluative coda (lines 286-936)

Many paragraphs pack numbers into parentheticals and then close with a short judgement sentence. The shape repeats often enough to read as a template:

- 286-289: "... and closes exactly where a lower bound rises to meet it (even spheres)."
- 304-306: "In retrospect, Theorem ... shows that ... \emph{cannot} be extended by any facet at all."
- 426-427: "... the star bound $\SCst\le35$ stands."
- 697-698: "... is therefore a strict local maximum of coverage under all single-chain moves."
- 733-736: "... and the exact method of the next section settles what the annealer could not."
- 768-770: "... was thus one chain away from completion ..."
- 791-792: "The solver is strongest at finding covers; ..."
- 815-816: "The model does not scale: ..."
- 862: "... and Theorem~\ref{thm:maximal} now explains why rectangle-shaped fronts freeze."

**Recommendation.** Keep the codas that carry a caveat or a number. That covers 442-443 ("Single seeds, one lineage per complex: ..."), 524-525, 791-795 and 815-816. Cut or rewrite the purely evaluative ones (426-427, 697-698, 733-736, 862) as in A7, A8, A5 and A16. Several of those also overclaim.

### B3. The contributions are stated three times: abstract, introduction, conclusion (55-81, 113-144, 911-923)

There is no bulleted contributions list. Instead, the introduction's two italic-led paragraphs restate the abstract clause by clause, and the first paragraph of the conclusion restates them again:

- **Star cover gives $\SCst\le\rho-1$ without search:**
  - 56-58: "The star cover ... gives $\SCst(K)\le\rho(K)-1$ ... in seconds"
  - 115-116: "gives $\SCst(K)\le\rho(K)-1$ without search"
  - 914-915: "the star cover, which makes the first move search-free"
- **Annealer covers $S^2$ to $S^6$ and the cube:**
  - 60-61: "finds three-domain covers of $S^2,\dots,S^6$ and of the cube boundary"
  - 120-122: "it finds three-domain covers of $S^2$ through $S^6$ and of the cube boundary"
  - 913-914: "solves the classical targets in seconds to hours"
- **The icosahedron stall is not an obstruction:**
  - 79-80: "on the icosahedron no such obstruction exists and the stall was a search failure"
  - 143-144: "the stall on the icosahedron was not an obstruction, and its exact completion gives $\SCst\le3$"
  - 918-919: "cannot express the global re-routing of a chain that completes an open door (the icosahedron, ...)"
- **Star rectangles are maximal domains:**
  - 77-79: "every star rectangle of the hemi-icosahedron, the Möbius band and the torus is a maximal domain"
  - 142-143: "the star rectangles of three surfaces are maximal domains"
  - 919-921: "the rectangle family, whose members are maximal domains on three of the surfaces"
- **Minimality is the shared property:**
  - 137-139: "share one combinatorial property, minimality"
  - 925-926: "The property shared ... is minimality"

**Recommendation.** Keep the introduction, which also maps results to sections. Reduce the conclusion's first paragraph to what is new there: the two limitations of the annealer, rewritten without A1-A3. Keep the open-questions paragraph (934-939) as it is.

### B4. Stock openings, colon and semicolon chaining, italic lead-ins, narrative framing

**(a) Count-announcement openings.** Nine sentences open by announcing a count. Some are useful; others only add a number to count.

| Line | Opening | Verdict |
|---|---|---|
| 110-111 | "The method has two halves, and the paper's organisation follows them." | Cut |
| 132 | "Two sources supply the families: ..." | Keep (it names them) |
| 146 | "Three kinds of statement appear and are never conflated: ..." | Tighten (A12) |
| 184 | "Two elementary facts are used repeatedly." | Keep |
| 301 | "Two mechanisms are consistent with the record: ..." | Fine. "the record" is lab-notebook; use "these runs" |
| 729 | "Table~\ref{tab:audit} separates the stalls into two kinds." | Fine |
| 772 | "Combining the two halves gives a solver ..." | Ambiguous: not the same "two halves" as line 110. Use "Combining the outer SAT with the single-domain decision ..." |
| 853 | "Four remarks." | Cut |
| 917 | "The annealer is weak in two precise ways: ..." | Tighten (A16) |

**(b) Colon and semicolon chains.** Outside table rows the body has roughly 96 semicolons and 48 clause-introducing colons in about 890 lines. Sentences that chain three or more clauses with these marks:

- 75-80: abstract, colon followed by a semicolon chain: "They also explain the annealer's stalls: on these surfaces ...; on the icosahedron ..."
- 139-144: "Section~\ref{sec:stall} uses both families to dissect every stalled state ...: the stalls on ... are rigid-closed dead ends, and ...; the stall on the icosahedron was not an obstruction, ..."
- 282-289: "It cannot fail and costs seconds (...); it returns a complete verified cover, ... The gap ... is the restriction ...; it is large on sparse complexes ..."
- 434-442: see A10.
- 774-780: "... an outer SAT proposes ...; the single-domain decision checks each class; a non-domain class yields an unsat core, ... SAT returns chains ...; UNSAT is a statement ..."
- 912-915: see A2.
- 934-939: open questions, three semicolons. Acceptable as a list, but it would read better as an itemised list.

**Recommendation.** Split the 434-442 and 139-144 sentences. Turn 774-780 into a numbered three-step description, or into an algorithm environment like Algorithm 1.

**(c) Italic lead-ins.** There are nine \emph{...} lead-ins, in addition to seven \paragraph headings:

- 55 and 65: "\emph{Upper bounds.}", "\emph{Lower bounds.}" (inside the abstract);
- 113 and 127: "\emph{Upper bounds are explicit covers.}", "\emph{Lower bounds are rigid subcomplexes.}";
- 278: "\emph{The star cover as a method}";
- 853, 856, 859, 863: the four remarks.

The two at 184-185 ("\emph{Heredity}", "\emph{Facet classes}") name defined facts and are fine. The abstract lead-ins are unusual for arXiv abstracts; plain topic sentences would do. The four remarks at 853-866 would read better as a short itemised list with neutral labels (A5, A6).

**(d) A repeated narrative arc.** The paper keeps returning to one story, in which the annealer's stalls pose a question that rigid subcomplexes answer:

- 75: "They also explain the annealer's stalls"
- 140: "uses both families to dissect every stalled state"
- 304: "In retrospect, ..."
- 735-736: "settles what the annealer could not"
- 862: "now explains why rectangle-shaped fronts freeze"
- 916-917: "they answer the question the stalls had posed"
- 921-922: "it is right to stall"

Once, in the introduction, the framing is fine. Repeated, it sounds generated, and three of these sentences overclaim (A3, A8, A9).

---

## Side notes for other passes (not prose issues; noticed while reading)

- **S1. "Three triangulations of $S^2$" is used for different sets.**
  - Line 108 counts three beyond the simplex boundaries.
  - The Table 1 caption (273-274) gives "$\rho=3,8,36$": $\partial\Delta^3$, cube, dodecahedron.
  - Section 10 (856-858) gives "$\rho$ runs $3,8,24$": $\partial\Delta^3$, cube, icosahedron.
  - The paper actually treats four triangulations of $S^2$.
- **S2. The gap $\rho-1$ vs $\SCst$ is incomplete (line 289).** The parenthetical "(even spheres)" omits $\partial\Delta^{n+1}$ for $n=3,5,7,9$, where $\rho-1=2=\SCst$ by Theorem 5.5.
- **S3. Possible conflict over "homotopically rigid" (line 930).** The line says "Every rigid piece found is also homotopically rigid". But lines 519-520 say contiguity classes of walks "are finer than homotopy", and the walk family consists of walks in different contiguity classes. Remark 5.4(c) checks this only for the $\Gamma_w$. Either the walk family was also checked or the sentence overstates.
- **S4. Unjustified "strict local maximum" (line 697).** It does not follow from maximality of the rectangles (A7).
- **S5. Notation clashes.**
  - $L$ is the set of uncovered facets (665) and also a number of links (741; Table 6's "none ($L\le12$)").
  - $\tau$ is the transversal number (227), the rung overhead (377), and an empty triangle (514).
- **S6. Complex count (line 591).** "all eleven complexes of Table~\ref{tab:rho}": the table has twelve rows. Check which one is excluded.
- **S7. Auditor claim (lines 80-81).** The abstract's claim about the independent auditor contradicts 886-887 (A12). This should also be raised under reproducibility.
