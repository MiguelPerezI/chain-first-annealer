# Pass 5: Exposition review

Paper: `review/paper.numbered.txt` (line numbers refer to that file).
Standards applied: Tao, "On writing"; Poonen, "Practical suggestions for mathematical writing"; Conrad, "Advice on mathematical writing"; Knuth, Larrabee and Roberts, "Mathematical Writing".
Target reader: a topologist reading arXiv math.AT.

Section numbering as compiled: 1 Introduction (l.93), 2 Background (l.154), 3 Star cover (l.192), 4 Annealer (l.291), 5 Descents (l.429), 6 Rigid subcomplexes (l.474), 7 Anatomy of a stall (l.661), 8 Exact methods (l.738), 9 CP-SAT (l.797), 10 Results (l.818), 11 Certificates (l.868), 12 Concluding remarks (l.909). The CP-SAT section is Section 9, not Section 8. Tables: 1 = tab:rho, 2 = tab:annealer, 3 = tab:descent, 4 = tab:floors, 5 = tab:audit, 6 = tab:surfaces.

Each finding gives: quote and line | problem | cost to the reader | what to cut, move or add. Mathematical findings are labelled ERROR, GAP or STYLE.

---

## Overall assessment

The mathematical core is short and clean: Theorem 3.1 with Corollary 3.2, Theorem 6.2, Lemma 6.3 with Theorem 6.4, and Theorem 7.1. A topologist could read it in a few pages. Around it sits a large amount of run-log material: seeds, script names, run identifiers, rung timings and hardware. The paper calls the kinds of statement "never conflated" (l.146), yet the abstract and the stall narrative claim more than the tables show (A1 to A5). The units of the word "floor" change between tables and prose (D1). Four symbols carry three or four meanings each (D2 to D4). There is no single place where the main results are stated precisely (B1). Most of the reader's time goes to these problems, not to the mathematics.

---

## A. Claims of significance not supported by what the paper shows

**A1. ERROR: the abstract's stall claim is contradicted by Table 5.**
- Quote, l.75–77: "on these surfaces and on $\partial\Delta^4$ every uncovered facet of a stalled state closes a rigid subcomplex in every domain". Here "these surfaces" means the ones just listed (l.73–75): the Möbius band, the torus, the hemi-icosahedron and the hemicube.
- Problem: Table 5 gives dead counts of "$0/2$" (l.714) and "$0/1$" (l.715) for the Möbius stalls. It also gives "$54/56$" (l.708), "$200/202$" (l.709) and "$27/28$" (l.710). The torus has no row in the audit at all. So "every" is false for the Möbius band and unsupported for the torus.
- Cost: a reader who checks the abstract against Table 5 will distrust the paper's other summaries.
- Fix: limit the sentence to the states where all doors are dead (`rp2_k5_hybrid`, `klein_k8_r1`, the $S^3$ states), or say "all but at most two". Remove the Möbius band and the torus from its scope.

**A2. ERROR: the abstract says every cover is independently audited, but the paper says three were not.**
- Quote, l.80–81: "Every cover reported is verified link by link by an auditor sharing no code with the search."
- Problem: Table 6 marks the hemicube, hemi-octahedron and hemi-dodecahedron covers "internal". The caption says the auditor "cannot yet rebuild the complex", so "only the search's own verifier was run" (l.846–849, also l.885–887). The hemicube upper bound $\SCst\le6$ appears in the abstract (l.75) and in Theorem 6.6 (l.638), and it rests on one of these unaudited covers.
- Cost: this contradicts the three-tier labelling of l.146–150 on a headline bound.
- Fix: either audit these covers before posting, or qualify the abstract and Theorem 6.6. For example, mark the hemicube upper bound "(internally verified)".

**A3. ERROR: the abstract drops the hypothesis $w\neq\mathrm{id}$.**
- Quote, l.69–71: "on any complex with no dominated vertex the graph of every order-preserving simplicial self-map is rigid".
- Problem: the graph of $\mathrm{id}$ is the diagonal, and there $\pi_1=\pi_2$. Theorem 6.4 (l.553) and the introduction (l.135) both carry the hypothesis $w\ne\mathrm{id}$.
- Cost: the statement is false as written, in the most-read paragraph of the paper.
- Fix: add "non-identity". In the same sentence, "which contains the rigid spheres" has an unclear antecedent. Say "this family contains the rigid spheres".

**A4. GAP: "dead end" and "strict local maximum" are claimed beyond what the audit shows.**
- Quote, l.731–733: "(almost) every door is shut by a hollow triangle or a rigid sphere, the state is a dead end of any search, and only a re-partition of the domains can continue". Also l.140–142: "the stalls on $\mathbb{RP}^2$, the hemicube, the Klein bottle and $\partial\Delta^4$ are rigid-closed dead ends".
- Problem: a state with a live door can still gain that facet; for example, 2 of the 56 facets at l.708 and 1 of the 28 at l.710 are not dead. The "exact completion: none" column tests $D_j\cup L$ for the whole of $L$ (l.724–725, l.751–752), not single live facets. So the table does not show that these states are dead ends.
- Same issue, l.695–698: "no single-chain move of any width can gain a facet ... is therefore a strict local maximum of coverage under all single-chain moves". Theorem 7.1 says each rectangle is a maximal domain. A move on chain $j$ may still drop facets of $D_j$ that other, overlapping diagonal rectangles also cover, and gain a new facet. Maximality of $D_j$ alone does not exclude this, and nothing shown supports "strict".
- Cost: these are the paper's main explanatory claims about the annealer, and a careful reader cannot verify them.
- Fix: the author must supply an argument or computation for "dead end" (for example, single live facets tested one at a time) and for "strict local maximum" (an argument that covers overlapping domains). Otherwise weaken the wording to what Table 5 shows.

**A5. ERROR (expository): the hemi-dodecahedron is put in the wrong category.**
- Quote, l.733–736: "On the icosahedron, the hemi-dodecahedron and the Möbius $149$-states the doors are open: no known obstruction forbids the extension, and the exact method of the next section settles what the annealer could not."
- Problem: the hemi-dodecahedron row (l.713) shows "$6/22$" dead, so not every door is open, and its exact completion is "none (doors in four domains)". The exact method did not settle it. The Möbius 148-state (l.714, $0/2$ dead, completion "none") fits neither category.
- Fix: take the hemi-dodecahedron out of the "settled" sentence and give it, and the 148-state, a third category ("open doors, completion not found").

**A6. GAP: the proof of Theorem 6.6 names the wrong rigidity argument.**
- Quote, l.644–645: "the families being rigid by the winding argument and Theorem~\ref{thm:graphs}".
- Problem: the walk family is "all rigid closed walks of length $\le4$ (classes computed exactly)" (l.597–598). Their rigidity comes from the union–find computation of contiguity classes (l.517–518), and those classes are "finer than homotopy" (l.519). It does not come from a $\Zt$ winding. Similarly, l.684 says "Each witness is a hand proof by the winding argument", but on the torus the classes separate integral windings (7 classes, l.521) and on the Möbius band there are 3 classes (l.683). A $\Zt$ winding argument does not obviously give these.
- Cost: the reader cannot tell which parts of the lower bounds are hand proofs and which rest on computation.
- Fix: say explicitly that the rigidity of the walk family rests on the exhaustive class computation, a second computer-assisted ingredient next to the SAT step. Limit "hand proof by the winding argument" to the complexes where it applies.

**A7. GAP: the scope of "homotopically rigid" and of the conclusion drawn from it.**
- Quote, l.585–589: "On the complexes of this paper, however, every $\Gamma_w$ has even mod-$2$ degree or acts non-trivially on $H^1(K;\Zt)$ ... (checked: no exception among $3891$ maps on the icosahedron, $597$ on the Klein bottle, $181$ on the hemi-icosahedron)". Also l.930–932: "Every rigid piece found is also homotopically rigid, so the level-$0$ excess on these complexes is a resolution effect".
- Problem: the check covers 3 complexes, but the claim is made for all of them. Line 930 extends it to every rigid piece, including the walk family, which l.519 says is detected by classes finer than homotopy. The "so ... resolution effect" step is an interpretation, not a consequence of anything proved. Separately, "even mod-$2$ degree" is an odd phrase: a mod-2 degree is 0 or 1.
- Fix: state on which complexes, and for which families, homotopic rigidity was checked. Present l.930–932 as a heuristic, or delete it.

**A8. STYLE: minimality is presented as explaining the odd-sphere gap, but it does not separate anything.**
- Quote, l.137–139: "shows that the odd spheres and the surfaces share one combinatorial property, minimality". Also l.925–926: "The property shared by the odd spheres and the stalling surfaces is minimality".
- Problem: by l.535 the even spheres are also minimal, and by Remark 6.5(d), l.590–591, all complexes in Table 1 are. A property every example has cannot distinguish $\SCst>\TC$ from $\SCst=\TC$. The conclusion itself concedes this at l.927.
- Fix: in the introduction, say that minimality is the hypothesis that makes Source 2 available, not a shared feature that explains the gap.

**A9. STYLE: proof certificates for the UNSAT results are not mentioned.**
- Quote, l.601: "an UNSAT row is a theorem for chains of every length". Also l.892–893: "The CP-SAT infeasibilities ... are solver outputs without proof logs".
- Problem: the paper flags missing proof logs for CP-SAT but says nothing about whether the CaDiCaL UNSAT results of Table 4, which carry Theorem 6.6, have checked DRAT or LRAT proofs.
- Fix: the author must state whether proofs were emitted and checked. If they were not, label Theorem 6.6 on the same footing as the CP-SAT results.

**A10. STYLE: smaller overclaims.**
- l.57–58: "an exactly computable set-cover constant $\rho(K)$ in seconds". Set cover is not solvable in seconds in general; this holds for these instances (l.244). Say "for every complex here".
- l.140: "dissect every stalled state". Table 5 has no row for the torus, dodecahedron or hemi-octahedron stalls listed in Table 3. Say "the recorded stalls of Table 5".
- l.921–923: "the floors show how close the certified values are to what can be proved". The floors show what this family proves. Say that.
- l.767–770: the completing chain "is not reachable by the local proposals, each of which is uphill". No evidence is given. Supply it or soften the claim.

---

## B. Introduction, motivation and prior work

**B1. No precise statement of the main results in the introduction.**
- Quote, l.107–110: "This paper computes or brackets $\SCst$ at level $0$ for the simplex boundaries up to $S^9$, three triangulations of $S^2$, ...".
- Problem: the values are never stated in the introduction. They are spread across the abstract, Theorem 6.6 (l.632), Proposition 8.1 (l.757) and Table 6 (l.820), in Sections 6, 8 and 10.
- Cost: to learn what is proved, a reader must reach page 12 or so, or rebuild it from the abstract.
- Fix: put a "Main results" theorem in Section 1 that merges Theorem 6.6 and Proposition 8.1 and labels each part (audited cover, computer-assisted, internal-only). Point to Table 6.

**B2. Why level 0, and why "strict", is not motivated.**
- Quote, l.103–105: "At subdivision level $0$ it is an invariant of the triangulation". Also l.180: "A cover by $k$ domains is a system of $k$ piecewise-linear motion planners."
- Problem: the word "strict" is never explained (grep finds it only in the macro, the abstract and the bibliography). Nor is it said what the non-strict invariant is or how the results bear on it. A topologist will ask why a non-topological invariant of a triangulation deserves study. One sentence on motion planners is not enough.
- Cost: the significance of "$\SCst>\TC$ at level 0" (l.72, l.853–856) is unclear without this.
- Fix: the author must supply (i) what "strict" means and what the non-strict version is in \cite{G18}, and (ii) a short paragraph on why level-0 values matter, for example as the complexity of discrete planners on a fixed mesh, or what they say about how many subdivisions are needed.

**B3. Prior work is compared only vaguely, and the companion notes are not accessible.**
- Quote, l.104–105: "almost nothing was known about it beyond the circle and the wedge of two circles \cite{OLGB21}". Also l.478: "Proofs omitted here are in the companion note \cite{PM26b}". Also l.989: "Companion note, 2026"; l.995: "Supplementary note, 2026".
- Problem: (i) It is not said what \cite{OLGB21} or \cite{G18} actually established: which values, and by what method. (ii) The odd-sphere result for $n=5,7,9$ is decided in \cite{PM26b} (l.627–628), and the Möbius hand proof is there too (l.635–636). The introduction still lists these as results of "this paper", and Table 4 has a row only for $\partial\Delta^4$. (iii) \cite{PM26} (the conditional Möbius result, l.654) is not mentioned in the introduction. (iv) Neither note has an arXiv identifier or URL, so readers cannot check the omitted proofs.
- Cost: a referee cannot tell what is new here, and parts of Theorem 6.6 cannot be checked.
- Fix: add a "Relation to prior work" paragraph that states, for each result, whether it is new, improves \cite{PM26}, or is reproduced from \cite{PM26b}. Give arXiv identifiers for both notes, or include the omitted proofs.

**B4. The relation of Lemma 6.3 to Barmak–Minian is not stated.**
- Quote, l.532: "Such complexes are the \emph{minimal} complexes of Barmak--Minian \cite{BM12}", followed by Lemma 6.3 with its own proof.
- Problem: the theory of minimal complexes in \cite{BM12} concerns exactly this situation: maps in the contiguity class of the identity on a minimal complex. The reader cannot tell whether Lemma 6.3 is new or a known fact.
- Fix: the author should check \cite{BM12} and either attribute the lemma or say how it differs. Contiguity classes and strong homotopy types are also related; one sentence on this would place Sections 6.1 and 6.2 in context.

**B5. The comparison with \cite{OLGB21} rests on anecdote.**
- Quote, l.295–301: "Our faithful GPU port of it ... froze every replica ... an earlier C++/MPI version on $96$ cores never completed one cover in $120$-hour jobs (authors' runs, not measurements of \cite{OLGB21})". Also l.301: "Two mechanisms are consistent with the record".
- Problem: the paper's methodological claim (the annealer against the randomized greedy) is supported only by the authors' re-implementations on one complex, and the explanation is speculative.
- Cost: this is a paragraph of lab history before the reader sees what the annealer is.
- Fix: cut to two sentences (greedy growth stalled in our port on $\partial\Delta^3$; Theorem 7.1 shows why rectangle fronts cannot grow), and move the details to Section 11 or a supplement.

**B6. The source triangulations are missing for the cube, the dodecahedron, the Császár torus and the Klein bottle.**
- Quote, l.271–273 (Table 1 caption): "The hemicube and hemi-octahedron are subdivided ...; the pentagons of the hemi-dodecahedron are fanned."
- Problem: the cube boundary (8 vertices, 12 triangles) and the dodecahedron boundary (20 vertices, 36 triangles) are not simplicial as polyhedra. The choice of diagonals or fans is not given, and $\rho$ depends on it (l.274: "$\rho$ is combinatorial"). "Cervone" (l.264) and "Császár" (l.263) are named without citations.
- Fix: say how these were triangulated (or give the facet lists in the paper) and cite the sources of the torus and Klein bottle triangulations.

---

## C. Definitions without the examples a reader needs

**C1. The ordered product $K\times K$ has no worked example.**
- Quote, l.159–165: "the complex of all nonempty chains $S\subseteq V\times V$ ... Its facets are the monotone lattice paths in $s\times t$ ... there are $\binom{2d}{d}$ of them over every \emph{cell}".
- Cost: every facet count afterwards (18, 96, 500, 600, ...) and the phrases "grid point" (l.511, 742, 800), "row and column" (l.205, 582), "staircase" and "cell" depend on a picture the reader must build alone.
- Fix: add one small example, such as $\partial\Delta^2\times\partial\Delta^2$ (9 cells, 18 facets) or one cell $s\times t$ of $\partial\Delta^3$ with its 6 paths, possibly as a figure, and say "$|K\times K|=F^2\binom{2d}{d}$". Define "grid point" as an element of $V\times V$. Lines 166–167 repeat l.159–161 almost word for word; cut them.

**C2. "Hollow triangle", "slice" and the winding invariance are packed into one paragraph, and the example comes only at l.685–688.**
- Quote, l.506–509: "let $w_u(f)=\sum_i u(f(y_i)f(y_{i+1}))$. Contiguous maps $C_m\to K$ have the same winding (add the cocycle relation on the two triangles $a,b,b'$ and $a,a',b'$ of each contiguity square $\{a,b,a',b'\}$ and sum over the cycle)."
- Problem: $C_m$ and $y_i$ are never defined. The invariance of winding under contiguity is the lemma behind all of Source 1, but it is a parenthesis with no label, so it cannot be cited, and Theorem 6.6 cites it loosely ("the winding argument", l.645). The notation $\pi_1\circ Z$ (l.512) treats a subcomplex $Z$ as a map $C_3\to K$ without saying so. The one concrete hollow triangle, $(0,0),(0,2),(5,5)$, is buried in the proof of Theorem 7.1.
- Fix: split Section 6.1 into a definition (closed walk, hollow triangle, slice), a labelled lemma (contiguity preserves the $\Zt$ winding) with the proof written out, and an example. Move the l.685–688 example here. Report the class counts of l.519–525 in a small table rather than one long sentence.

**C3. "Door", "rung", "diagonal rectangle" and "private facet" are used without definition.**
- Quotes: "doors in four domains" (l.713); "every door is shut" (l.731); "A \emph{warm} rung" (l.372, the term "rung" itself never defined); "five diagonal rectangles, the $60$ private facets of the sixth" (l.696).
- Cost: Section 7 and Table 5 are written in terms of "doors", and the reader has to guess that a door is an uncovered facet that is not dead.
- Fix: define "door" next to "dead" (l.665), "rung" and "ladder" at l.372, and "diagonal rectangle" ($D(v,v)$) and "private facet" (a facet in exactly one domain) at l.696.

**C4. "Dead" is defined against all rigid subcomplexes but measured against one family.**
- Quote, l.665: "call $f\in L$ \emph{dead} if $D_j\cup\{f\}$ contains a rigid subcomplex for every $j$". Compare l.721–722: "closes a rigid subcomplex of the family of Table~\ref{tab:floors}".
- Problem: the definition quantifies over all rigid subcomplexes, but Table 5 counts against a finite family. The two notions differ (an open door may still be dead). "$D_j\cup\{f\}$" also means the subcomplex generated, which is not said.
- Fix: define "dead relative to $\mathcal Z$" and use that phrase in Table 5 and in Section 7.

**C5. "Rectangle arithmetic" is used but never explained.**
- Quote, l.859–861: "rectangle arithmetic predicted the two-chain plateaus $460=23\cdot20$ on $\partial\Delta^4$ and $2380=34\cdot70$".
- Cost: the factors 23, 20, 34 and 70 cannot be reconstructed from the text. The word "predicted" also suggests a prediction made before the runs, which the reader cannot check.
- Fix: one sentence saying what each factor counts, or cut the remark.

---

## D. Notation

**D1. "Floor" changes units between Table 4, Table 6 and the prose around them.**
- Quotes: Table 4 caption, l.624: "``floor'' is in domains". Table 6 caption, l.843–844: "``floor'' is the best lower bound on $\SCst$". So the Möbius floor is "$\mathbf 3$" at l.611 and "$\mathbf 2$" at l.831. Directly below Table 6, l.864–866 switches back: "far above the floor ($4$); on the torus no cover below $\rho=11$ is known although the floor is $4$", while Table 6 has just printed torus floor $3$ and hemi-octahedron floor $3$.
- Cost: high. The reader has to convert units each time and will think the numbers disagree. The abstract (in $\SCst$), Table 3 "lowest verified" (in domains, l.450), Table 4 "$\TC{+}1$" and the conclusion "between $4$ and $11$ domains" (l.937) all add to the confusion.
- Fix: choose one unit, preferably $\SCst$, everywhere outside the definition of $\chi$. Report $k$ only where a SAT instance at $k$ is meant, and never call it "floor". Relabel Table 3 "lowest verified $k$".

**D2. $\tau$ has four meanings.**
- l.227: transversal number "$\tau$ be the least size of a set of vertices meeting every facet". l.377: rung overhead "$\tau\approx40$\,s ... $4\tau\approx2.7$\,min". l.513–514: empty triangle "slice $\tau\times\{c\}$ over an \emph{essential empty triangle} $\tau$". l.566: face "$S_\tau\subseteq S_\sigma$ for $\tau\subseteq\sigma$".
- Fix: keep $\tau$ for the transversal number, which is the meaning used in Table 1. Use $t_0$ for the overhead and another letter for the empty triangle.

**D3. $L$ means both a number of links and a set of facets, sometimes in the same line.**
- l.171: "a \emph{contiguity chain} of $L$ links". l.665: "uncovered facets $L$". Table 5, l.705–707: column "$|L|$" equal to "$60$" next to "none ($L\le12$)" in the same row. l.751–753: "whether $D_j\cup L$ is a domain ... at $L=8$".
- Cost: the reader must decide in each sentence which $L$ is meant.
- Fix: rename the uncovered set, for example to $U$.

**D4. $d$, $w$ and $c$ are overloaded.**
- $d$: dimension (l.164: "pure of dimension $d$ ... $\binom{2d}{d}$") and maximum star size (l.228: "$d=\max_v|\operatorname{star}(v)|$"), sixty lines apart. In Table 1, $d=n{+}1$ for $\partial\Delta^{n+1}$ reads naturally as a dimension.
- $w$: a vertex in $D(v,w)$ (l.197) and in Algorithm 1 (l.357, "a vertex $w$"); a self-map in $\Gamma_w$ (l.551); a winding $w_u$ (l.507); a weight $w_\sigma$ (l.323).
- $c$: constant map $c_x$ (l.194), vertex in $\tau\times\{c\}$ (l.513), $\Gamma_c$ (l.582), and fit constant "$c\,t^{0.8}$" (l.378).
- Fix: give the star size its own letter, and the self-map a letter other than $w$ (for example $f$ or $\theta$). Drop the fit constant.

**D5. A "tuple of $k$ chains" is written as a single chain.**
- Quote, l.308–310: "A \emph{state} is a tuple of $k$ chains $C=(\varphi_0,\dots,\varphi_{c_{\max}})$".
- Problem: the displayed object has one chain index, but $b_j(\sigma)$ (l.316) is indexed by the chain $j$.
- Fix: write $C=(C_1,\dots,C_k)$ with $C_j=(\varphi_{j,0},\dots,\varphi_{j,c_{\max}})$.

**D6. One object has four names.**
- "product $D(v,w)$ of two vertex stars" (l.114), "product domains" (l.196), "rectangle" (l.280, 286), "star rectangle" (l.78, 675). $\rho$ is "set-cover constant" (l.57) and "rectangle constant" (l.269).
- Fix: name it once ("star rectangle $D(v,w)$") and use that name throughout.

**D7. Run identifiers and repository paths are used as mathematical labels.**
- Quotes: Table 5 rows "\texttt{rp2\_k5\_from\_k6\_\dots7232}" (l.708), "\texttt{mobius\_k3\_cold\_s4}, \texttt{\dots\_stretch\_from\_149}" (l.715), "\texttt{s3\_k2\_v2\_point}, \texttt{s3\_k2\_A}, \texttt{s3\_k2\_v2\_track}" (l.716). Table 6 sources "\texttt{circle\_probe3}", "\texttt{wedge\_k3\_v2}" (l.827–828). The Table 3 caption (l.463–468) is a list of directories.
- Problem: "rp2" names one of four $\mathbb{RP}^2$ models (the hemi-icosahedron) without saying which, and the suffixes (`v2`, `_A`, `7232`) mean nothing to a reader. Path roots also differ: `scripts/rigid_analysis/` (l.600), `opti/scripts/rigid_analysis/` (l.902), `paper-overleaf/paper/scs_sat.py` (l.800), bare `certificates/learned_*.json` (l.791), `src/` (l.278).
- Cost: Table 5 is the paper's central evidence table, and its first column cannot be read.
- Fix: label rows by complex, $k$ and coverage (for example "hemi-icosahedron, $k=5$, $540/600$, rectangle state"). Move run identifiers to one certificate index in Section 11 that maps label to path, and use one path root throughout.

**D8. Table 4's "SAT at $k$" column can be read as "a cover exists".**
- Quote, l.609: header "UNSAT at $k$ & SAT at $k$"; l.613: "$5$ ($540$\,s)"; l.615: "$5$: undecided".
- Problem: SAT here means the avoidance instance is satisfiable: the family does not exclude $k$ classes. It does not mean that a $k$-cover exists, and for the hemi-icosahedron at $k=5$ that question is open. An entry "undecided" in a column headed "SAT" contradicts its header.
- Fix: relabel the columns "family excludes $k$" and "family avoidable at $k$", and put "undecided" in a separate status column.

**D9. The units of the "facets" column and the hardware differ across Table 2.**
- Quote, l.389: column "facets", meaning facets of $K\times K$ (Tables 3 and 6 use "$|K{\times}K|$"). l.415: "$^\S$Eight-rung ladder on an RTX PRO 6000 ($S=64$ cold, $S=256$ guided)", in a wall-time column that otherwise reports T4 runs at $S=4096$. The column "certified domains" also holds the uncertified $k=2$ plateaus (l.402–404, "two-rectangle value"). The rows for $S^3$ and $S^5$ say "$\SCst\le2$" (l.393, 395), although Theorem 6.6 proves equality.
- Fix: head the column $|K\times K|$. Move the $k=2$ plateaus to a separate small table or to the text. Report the $S^6$ wall time apart from the T4 rows. Change the $S^3$ and $S^5$ entries to "$=2$ (Thm 6.6)" or to "cover found".

---

## E. Organisation and level of detail

**E1. The CP-SAT section (Section 9) is historical and sits after the results that supersede it.**
- Quote, l.799: "Before the rigid-sphere argument we attacked $\partial\Delta^4$ at $k=2$ with a direct CP-SAT model". Also l.809: "Theorem~\ref{thm:floors} now gives the unconditional statement". Also l.651: "The first statement upgrades the solver result of Section~\ref{sec:sat}", a forward reference from Section 6 to Section 9.
- Cost: a full section of encoding validation (1100 random chains, five solver controls, $L$-ladder timings) for a result the paper no longer needs.
- Fix: reduce to one remark at the end of Section 8 (the direct model does not scale, which motivates the lazy solver; the measured domains needed at most 4 links). Put the validation in the repository.

**E2. The order of sections does not match the plan stated in the introduction.**
- Quote, l.110–111: "The method has two halves, and the paper's organisation follows them." The upper-bounds paragraph (l.123–125) lists Section 8 (exact tools) among the upper-bound sections, but it comes after the lower-bound Sections 6 and 7. Table 5 (Section 7) depends on Section 8 ("The last column is the exact decision of Section~\ref{sec:exact}", l.724–725), and the improved icosahedron bound, Proposition 8.1, appears only after the stall anatomy.
- Fix: either place Section 8 before Section 7, so the audit table uses tools already introduced, or rewrite l.110–125 to describe the real order.

**E3. Sections 4, 5 and parts of 8 read as a lab notebook.**
- Quotes: l.431–433: "ran \texttt{annealer\_stretch.py} ($\beta=5$, $\gamma=0.1$, $c_{\max}=40$, $S=4096$, $5000$ steps per epoch, seed $8233$ unless stated)". l.421–427, the dodecahedron paragraph: "$20$-hour campaign ... five warm escalations ... $172$ rungs of $2.5$\,min ... mean gain per rung falling from $11.7$ to below $1$", which ends by saying the star bound stands. l.377–379: "an empirical fit on the dodecahedron gives $\Delta\mathrm{cov}(t)\approx c\,t^{0.8}$". l.437–442: timings of individual cold runs. l.786–795: iteration counts of solver runs that gave no verdict.
- Cost: a math.AT reader spends more pages on run histories than on the theorems. The "recorded observations, not controlled comparisons" disclaimer (l.442–443) also admits that this material supports no general conclusion.
- Fix: keep in the main text what a topologist needs: the energy, the move set at one paragraph, Algorithm 1, the star seeding, and one sentence per complex on the outcome. Move parameters, seeds, rung schedules, the dodecahedron campaign and the solver iteration logs to an appendix or to the certificates repository.

**E4. The annealer is described twice.**
- Lines 331–345 (prose) and Algorithm 1 (l.352–368) describe the same loop step by step: initialisation, Metropolis steps, the block moves of "two to eight", copying from a neighbour with probability 1/2, elite replacement every second epoch, partition, reduce, verify.
- Fix: keep the algorithm, and reduce the prose to what the algorithm leaves out (stretch, collapse and seam moves; no convergence claim).

**E5. The proofs and the computations are uneven in detail.**
- Routine points are spelled out (for example, the proof of Theorem 3.1 checks $s\cup\{v\}=s$, l.206). The one non-routine argument a topologist would want to check, contiguity invariance of the winding, is a single parenthesis (l.508–509; see C2). The proof of Theorem 6.2 (l.499–501) does not say why the SAT encoding with "simplex $z$ absent from class $j$" variables (l.493–494) correctly encodes "$\gen{\mathcal F_j}$ contains no member of $\mathcal Z$".
- Fix: expand those two points, one paragraph each. The routine checks can stay as they are.

**E6. The concluding section opens with a riddle and repeats narrative.**
- Quote, l.911–912: "The expensive object turned out to be the wrong object twice, and the missing object once." Also l.912–915: "The randomised greedy hunts chains ... its plateaus pointed to the star cover".
- Cost: the reader decodes a riddle and then rereads the paper's history.
- Fix: cut the first paragraph down to the two precise weaknesses of the annealer (l.917–921). Keep the open-problems paragraph (l.934–939), which is good.

---

## F. Ambiguous sentences and inconsistent counts

**F1. Even spheres: "up to $S^6$" against "every even sphere".**
- Quote, l.853–854: "$\SCst=\TC$ on the circle, the wedge, the even spheres up to $S^6$". Compare Corollary 3.2, l.214–215: "with equality $=\TC(S^n)=2$ for even $n\ge2$", and the abstract l.58: "sharp on every even sphere".
- Problem: the corollary proves equality for all even $n$, so "up to $S^6$" either understates the result or refers to certificates without saying so. Table 6, l.829, similarly lists only "$n=2,4,6$".
- Fix: state "all even $n$ (Cor. 3.2); annealer certificates for $n\le6$".

**F2. "Three triangulations of $S^2$" refers to three different sets.**
- l.108: "three triangulations of $S^2$", besides the simplex boundaries, so the cube, icosahedron and dodecahedron. l.273–274: "Three triangulations of $S^2$ carry $\rho=3,8,36$", so $\partial\Delta^3$, the cube and the dodecahedron. l.856–859: "\emph{Three triangulations of $S^2$} ... $\rho$ runs $3,8,24$", so $\partial\Delta^3$, the cube and the icosahedron.
- Cost: the reader cannot tell which complexes are meant. The paper treats four triangulations of $S^2$.
- Fix: say "four triangulations of $S^2$" and name them each time.

**F3. "Respectively" is implied but not written.**
- Quote, l.523–524: "the icosahedron and cube boundaries have a single class for every length up to $5$ and $6$".
- Fix: add "respectively", or give each bound separately.

**F4. Unclear counts and references.**
- l.590–591: "on all eleven complexes of Table~\ref{tab:rho}". Table 1 has twelve rows, one of them the infinite family $\partial\Delta^{n+1}$. Say which eleven.
- l.455: "(log)" in the hemi-octahedron stall entry is unexplained.
- l.722–723: "the full mod-$2$ cohomological balance test of \cite{PM26b} agrees on every row where it was run". The test is not defined, and the rows where it was run are not named.

---

## G. Abstract and title

**G1. The abstract exceeds arXiv's limit.**
- Count: the source of l.51–81, joined with single spaces and with macros unexpanded, is 2229 characters and 327 words. With `\SCst` and `\TC` expanded, as arXiv metadata requires since custom macros are not available there, it is 2429 characters. Both exceed the 1920-character limit. The abstract in `arxiv/main.tex` is identical.
- Problem: it also tries to list every result, including annealer details ("descends from $24$ to $5$ domains", l.61–62) and the stall diagnosis (l.75–80, which carries the errors of A1 and A2).
- Fix: cut to about 1200–1500 characters: the definition, the two methods in one sentence each, the headline values (odd spheres, Möbius band, torus, the hemi-icosahedron and hemicube brackets, icosahedron $\le3$), and the computer-assisted status. Drop the descent figures and the stall sentence. Write out the macros.

**G2. The title fits the content, but it omits "strict" and "level 0".**
- Quote, l.37–38: "Explicit covers and rigid obstructions for simplicial complexity: from spheres to surfaces".
- Problem: every result concerns $\SCst$ at subdivision level 0, and the gaps $\SCst>\TC$ exist only at level 0. A reader of the title alone may expect statements about simplicial complexity in Gonzalez's general sense. The title does reflect both halves of the paper.
- Fix (optional): add "strict ... at level zero", for example "... for strict simplicial complexity at level zero: ...".

---

## Priority list for the author

1. Correct the abstract: A1, A2, A3, and cut it to 1920 characters or fewer (G1).
2. Unify the units of "floor" (D1) and relabel Table 4's SAT columns (D8).
3. Add a main-results theorem and a relation-to-prior-work paragraph to Section 1 (B1, B3), and make the companion notes accessible.
4. Support or weaken "dead end" and "strict local maximum" (A4), and fix the hemi-dodecahedron classification (A5).
5. Say what is computed and what is hand-proved in the rigidity of the walk family (A6, A7), and whether the UNSAT results have proof logs (A9).
6. Rename the overloaded symbols $\tau$, $L$, $d$ and $w$ (D2 to D4), and replace run identifiers in tables with descriptive labels (D7).
7. Compress Section 9 into a remark, and move the run logs of Sections 4 and 5 to an appendix or the repository (E1, E3).
