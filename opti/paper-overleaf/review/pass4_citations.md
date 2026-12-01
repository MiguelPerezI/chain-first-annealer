# Pass 4: citation verification

Paper: `review/paper.numbered.txt` (same text as `arxiv/main.tex`; bibliography at lines 941-997).
Date of checks: 2026-11-24. Every metadata check below used Crossref (`api.crossref.org`), the arXiv API (`export.arxiv.org`), zbMATH (`api.zbmath.org`) or the publisher or repository page. I read the full text of each published source from its arXiv PDF, and for G18 and OLGB21 also from the published version (NYJM PDF; the MDPI PDF via the Bursa Technical University repository).

---

## Part A. Bibliography entries

| Key | Status | Identifier(s) checked | Notes / mismatches |
|---|---|---|---|
| BM12 | CONFIRMED | DOI **10.1007/s00454-011-9357-5** (Crossref); arXiv:0907.2954 | Crossref gives *Discrete Comput. Geom.* 47(2):301-328, print issue March 2012 (online 7 May 2011). Authors are Jonathan Ariel Barmak and Elias Gabriel Minian. Everything matches. |
| CV17 | CONFIRMED | DOI **10.1007/s41468-017-0002-0** (Crossref); arXiv:1612.03133 | *J. Appl. Comput. Topol.* 1(2):199-213, December 2017. Everything matches. |
| F03 | CONFIRMED | DOI **10.1007/s00454-002-0760-9** (Crossref); arXiv:math/0111197 | *Discrete Comput. Geom.* 29(2):211-221, 2003. Everything matches. |
| FTY03 | CONFIRMED | DOI **10.1155/S1073792803210035** (Crossref); Zbl 1030.68089; arXiv:math/0210018 | *Int. Math. Res. Not.* 2003, no. 34, 1853-1870. Crossref gives only the first page; zbMATH confirms 1853-1870. Everything matches. |
| G18 | CONFIRMED (no DOI exists) | NYJM page https://nyjm.albany.edu/j/2018/24-16.html ; Zbl 1394.55004; arXiv:1701.07612 | NYJM page: "Volume 24 (2018) 279-292", published March 7, 2018. NYJM issues no DOIs, and a Crossref title+author query returned nothing. The arXiv version is **v1 only (7 pp.)** and differs substantially from the published version (14 pp.), including in its numbering (arXiv Def. 2.2 / Thm 2.6 = NYJM Def. 3.1 / Thm 3.5). Suggest giving the URL and arXiv id in the bibitem and citing results by the NYJM numbering. |
| KGV83 | CONFIRMED | DOI **10.1126/science.220.4598.671** (Crossref) | *Science* 220(4598):671-680, 13 May 1983. Everything matches. |
| OLGB21 | CONFIRMED | DOI **10.3390/math9192358** (Crossref); arXiv:2008.13290 (v2, 23 Feb 2021) | *Mathematics* 9(19), article 2358, published 23 Sep 2021. Authors are Carlos Ortiz, Adriana Lara, Jesús González and Ayse Borat. Everything matches. |
| ORTools | METADATA MISMATCH | https://developers.google.com/optimization/support/cite | Google's citation page recommends a separate CP-SAT entry for any publication that uses CP-SAT: `@software{cpsatlp, title = {CP-SAT}, version = {v9.x}, author = {Laurent Perron and Frédéric Didier}, organization = {Google}, url = {https://developers.google.com/optimization/cp/cp_solver/}, date = ...}`. The bibitem instead pairs the **general OR-Tools authors (Perron and Furnon)** with the CP-SAT title, and gives no version or year. The version used is pinned in `opti/requirements-sat.txt`: `ortools==9.15.6755` (PM26 also says "OR-Tools CP-SAT 9.15"). The same Google page also lists a paper: Perron, Didier, Gay, "The CP-SAT-LP Solver", CP 2023, LIPIcs 280, 3:1-3:2, DOI **10.4230/LIPIcs.CP.2023.3**. |
| PM26 | NOT FOUND as a publication; **publicly available as a file** | arXiv API and web search found nothing. Found at `opti/mobius_sc_strict.tex` / `.pdf`, which is tracked in the public repo and in tag `arxiv-v1` (raw URL https://raw.githubusercontent.com/MiguelPerezI/chain-first-annealer/main/opti/mobius_sc_strict.tex returns HTTP 200). | The title matches the bibitem exactly, and the file is dated "September 23, 2026". **The local file has no `\author` line**, so the bibitem's "M. Perez and J. Flores" cannot be checked against it. Suggest adding the repo path or URL to the bibitem. |
| PM26b | NOT FOUND (not publicly available) | arXiv API (title/abstract queries) and web search found nothing. The file exists only at `~/Downloads/rigid_note/rigid_subcomplexes.tex` (+ pdf). It is **not tracked** in `chain-first-annealer` or `simplicial-complexity-certificates`, and is not in the arXiv upload (`arxiv/` holds only `main.tex` and three `.sty` files). | The title and authors match the local file. The file calls itself "Supplementary note to the preprint *Explicit covers for simplicial complexity: from spheres to surfaces*" (line 26), which is an older title of this paper; the current title is "Explicit covers and rigid obstructions for simplicial complexity: ...". Naming is also inconsistent: the bibitem says "Supplementary note", while the text calls PM26b "the companion note" (lines 128, 478) and the PM26 bibitem also says "Companion note". |

**DOIs to add:** BM12 10.1007/s00454-011-9357-5; CV17 10.1007/s41468-017-0002-0; F03 10.1007/s00454-002-0760-9; FTY03 10.1155/S1073792803210035; KGV83 10.1126/science.220.4598.671; OLGB21 10.3390/math9192358. G18 has no DOI; use the NYJM URL and arXiv:1701.07612.

---

## Part B. Claims attributed to sources

### G18 (González, NYJM 24, 2018)

1. **Line 51, abstract: "González's strict simplicial complexity $\SCst(K)$ at subdivision level zero".** PARTLY SUPPORTED (STYLE).
   - G18 defines the invariant but does not use the word "strict" or the symbol $\SCst$. NYJM Def. 3.1 reads: "the (b, c)-simplicial complexity SC^b_c(K) ... is one less than the smallest cardinality of finite covers of Sd^b(K × K) by subcomplexes J for each of which the compositions ... are c-contiguous". After that, "we let SC^b(K) stand for the corresponding stable value" in c. So the paper's $\SCst(K)$ is G18's $\mathrm{SC}^0(K)$.
   - The name and notation come from **OLGB21** §1: "It is then natural to define SC_strict(K) as one less than the minimal cardinality of systems of piecewise linear motion planners whose domains cover K × K" and "(so SC^0_strict(K) = SC_strict(K))". The term "strict contiguity distance" also comes from OLGB21 §3.
   - Suggested wording: "the strict simplicial complexity $\SCst$ of [OLGB21], i.e. the invariant $\mathrm{SC}^0$ of [G18, Def. 3.1]". The same attribution occurs in PM26 (abstract: "J. González's strict simplicial complexity").

2. **Lines 98-103: "Gonzalez's simplicial complexity [G18] discretises it: on the ordered product $K\times K$ ... continuity becomes contiguity ... satisfies $\SCst(K)\ge\TC(\|K\|)$, and equals $\TC$ in the limit of barycentric subdivisions".** SUPPORTED.
   - NYJM (3.4): "SC^b_c(K) ≥ TC(‖K‖)".
   - NYJM Thm 3.5: "Equality holds in (3.6) for any finite K", where SC(K) is the stabilised value of SC^0 ≥ SC^1 ≥ ... (3.5).
   - The ordered product is used: "their product will be taken in the category of ordered complexes".
   - Caveat (STYLE): G18 subdivides the **product** Sd^b(K×K) and composes with an approximation ι; it does not subdivide K. "In the limit of barycentric subdivisions" (line 103) and "with equality after enough barycentric subdivisions" (line 179) could be read as $\SCst(\mathrm{Sd}^bK)\to\TC$, which G18 does not prove. Suggest "of $K\times K$ [G18, Thm 3.5]".

3. **Lines 169-179: contiguity, chains, domains, and "$\SCst(K)=\dots-1\ge\TC(\|K\|)$ [G18,OLGB21]".** SUPPORTED.
   - NYJM Def. 2.5: "contiguous ... provided ϕ(σ) ∪ ϕ′(σ) is a simplex of L for any simplex σ of K ... it is enough to verify the condition ... on maximal simplexes"; "a contiguity chain of length c".
   - OLGB21 Def. 2.3 uses facets directly.
   - Maps need not preserve order: NYJM §3 says "maps of complexes will not be required to preserve the given orderings".
   - Line 180, "A cover by $k$ domains is a system of $k$ piecewise-linear motion planners": NYJM §3 says "a piecewise linear motion planner".

### OLGB21 (Ortiz, Lara, González, Borat, Mathematics 2021)

4. **Lines 104-105: "almost nothing was known about it beyond the circle and the wedge of two circles [OLGB21]".** SUPPORTED, but the literature-wide part is UNCHECKED.
   - Circle: OLGB21 §5.1, "the optimal SC_strict(∂∆²) = 1 is attained though contiguity chains of length at most 9".
   - Wedge: OLGB21 §5.2, "OptimizedCovering recovers the well known equality TC(‖K‖) = 2 without requiring subdivisions". This is present in both the arXiv v2 and the published version (published line: "5.2. A Wedge of Two Circles").
   - G18 also has a level-0 circle bound, NYJM Prop. 4.1 "SC^0_3(K) ≤ 2", which is now superseded.
   - I did not survey whether any later paper computes level-0 values. Settling this needs a citation search on G18 and OLGB21. arXiv:1905.01440 and arXiv:2508.07052 use related invariants; their abstracts do not report level-0 values.

5. **Lines 282, 364, 871: "the greedy reduction of [OLGB21, Alg. 2]".** SUPPORTED.
   - The numbering is the same in both versions: arXiv v2 "Algorithm 2: Reduce", and the published PDF "The algorithm Reduce (Algorithm 2) attempts to reduce the size of a contiguity sequence".
   - It is greedy: "discarding the terms ϕℓ+1, ..., ϕℓ+m−1 ... whenever m > 1 is maximal with ϕℓ and ϕℓ+m contiguous".

6. **Lines 293-295: "The pipeline of [OLGB21] grows one domain at a time by budgeted random walks (LocalSearch)."** SUPPORTED, with a precision note.
   - LocalSearch is Algorithm 1: "Starting at ϕ, the search is done through a random walk ... Actual steps in the walk are tried ... at most M times".
   - Domains are grown one facet at a time by AddFacet / RCC (Alg. 3), and one domain at a time by Covering (Alg. 4): "The process is an iteration of RCC". Each candidate facet is tested with LocalSearch.
   - OLGB21 also has a global re-optimisation stage, OptimizedCovering (Alg. 5), which the sentence does not mention. Optional: name RCC/Covering as the growth procedure and LocalSearch as its subroutine.

### F03 (Farber, DCG 2003)

7. **Line 95: "Farber's topological complexity $\TC(X)$ [F03]"; lines 96-97: "we use the reduced convention".** SUPPORTED. F03 uses the **unreduced** convention: "TC(X) = 1 if and only if the space X is contractible".

8. **Line 223: "Equality for even $n$ is Farber's $\TC(S^n)=2$ [F03]".** SUPPORTED after converting conventions (STYLE).
   - F03 (arXiv) Theorem 8 states "TC(S^n) = 2, for n odd; 3, for n even" (unreduced). Reduced, that is 1 and 2, as the paper uses.
   - Suggest "(= 3 in the unreduced convention of [F03, Thm 8])". I used the arXiv numbering; check the DCG numbering.

9. **Line 845, caption: "$\TC$ is reduced [F03,FTY03,CV17]".** PARTLY SUPPORTED.
   - F03 and FTY03 state unreduced values; only CV17 is "normalized" (= reduced). The values in the table are correct after conversion: torus 2 (F03 Thm 9: "3, if g ≤ 1"), RP² 3, Klein 4, spheres.
   - **The wedge $S^1\vee S^1$, $\TC=2$ (line 828), is in none of the three cited sources.** F03 has no result on graphs or wedges; I searched its text for "graph", "wedge" and "bouquet". See the missing-citation list.
   - The torus value $\TC=2$ (line 637, Thm 5.6) carries no citation; F03 Thm 9 covers it.

### FTY03 (Farber, Tabachnikov, Yuzvinsky, IMRN 2003)

10. **Line 639: "$\TC(\mathbb{RP}^2)=3$ [FTY03]".** SUPPORTED after converting conventions.
    - FTY03 is unreduced. Its Cor. 14 states "If n is a power of 2 then ... TC(RP^{2^{r−1}}) = 2^r", which gives TC(RP²) = 4 at r = 2; Thm 12 agrees via the immersion dimension.
    - Reduced, the value is 3. CV17 §1 confirms: "The actual value of TC for N1 = RP2, equal to 3, has been first determined through" FTY.
    - STYLE: note the conversion.

### CV17 (Cohen-Vandembroucq)

11. **Line 640: "$\TC=4$ [CV17]" for the Klein bottle.** SUPPORTED. CV17 Theorem 1 reads "The normalized topological complexity of K is equal to 4", and its normalized convention is the paper's reduced one.

### BM12 (Barmak-Minian, DCG 2012)

12. **Lines 529-532: dominated vertex = "some $v'\ne v$ lies in every facet containing $v$"; "Such complexes are the *minimal* complexes of Barmak-Minian [BM12]".** SUPPORTED.
    - BM12 (arXiv) Def. 2.1 defines "dominated" through a cone link ("lk_K(v) is a simplicial cone v′L"). Remark 2.2 gives the facet form the paper uses: "A vertex v is dominated by a vertex v′ ≠ v if and only if every maximal simplex that contains v also contains v′".
    - Def. 2.6: "A complex K is a minimal complex if it has no dominated vertices".

13. **Lines 539-548, Lemma 5.3 (id contiguous only to itself), and line 926 ("the identity is contiguous only to itself").** CONSISTENT WITH BM12, but the result is not credited (**GAP: attribution**).
    - BM12 (arXiv) Prop. 2.7 states: "Let K be a minimal complex and let ϕ : K → K be simplicial map which lies in the same contiguity class as the identity. Then ϕ is the identity."
    - Its proof is the paper's proof: "ϕ(σ) ∪ σ is a simplex, and by the maximality of σ, ϕ(v) ∈ ϕ(σ) ∪ σ = σ ... Hence, ϕ(v) = v, since K is minimal."
    - BM12's statement covers the whole contiguity class, so it also contains the induction used in Thm 5.4 (lines 572-573).
    - Lemma 5.3 should cite [BM12, Prop. 2.7]. I used the arXiv numbering; check the DCG numbering.
    - Remark 5.5(d) (lines 589-592) is then an instance of BM12 Prop. 2.7 on minimal complexes; the brute-force check is a sanity check, not needed.

14. **Lines 535-537: "a complex without free faces has none, since deleting a dominated vertex is a strong collapse".** PARTLY SUPPORTED (STYLE).
    - The fact is true. If $v$ is dominated by $v'$ and $\sigma\ni v$ is a facet, then $\sigma\setminus\{v'\}$ is a free face of $\sigma$.
    - The stated reason needs BM12 Remark 2.4, "Thus, the usual notion of collapse is weaker than the notion of strong collapse" (a strong collapse is a collapse), and a non-trivial collapse needs a free face.
    - Suggest citing BM12 Remark 2.4, or giving the one-line free-face argument.

### KGV83

15. **Line 332: "under a Metropolis rule [KGV83]".** SUPPORTED as a citation for simulated annealing. The acceptance rule itself is due to Metropolis et al., *J. Chem. Phys.* 21(6):1087-1092, 1953, DOI **10.1063/1.1699114** (found via Crossref). Adding it is optional.

### ORTools

16. **Line 244 ("CP-SAT [ORTools], status OPTIMAL") and §9, lines 799-808 (CP-SAT model, no citation there).** SUPPORTED as tool use. Fix the metadata as described in Part A, and consider repeating the citation in §9.

### PM26 (local file `opti/mobius_sc_strict.tex`)

17. **Line 654: "the Möbius value, previously conditional on chains of at most $8$ links [PM26]".** SUPPORTED.
    - PM26 abstract: "INFEASIBLE for two-domain systems with chains of up to $L^\ast=8$ links, settling $\mathrm{SC}_{\mathrm{strict}}(K_M)=2$ within that planner class".
    - PM26 Cor. 3: "Within the class of planner systems with chains of at most $L^\ast$ links, $\mathrm{SC}_{\mathrm{strict}}(K_M)=2$".
    - The ladder ran only $L=6,8$ ("$P_{2,6}$ ... $P_{2,8}$ ... INFEASIBLE") and was extended to every $L\le8$ by stuttering. This is consistent with "at most 8".

### PM26b (local file `~/Downloads/rigid_note/rigid_subcomplexes.tex`; not public)

18. **Line 128: "develops the notion from the companion note [PM26b]: ... rigid if $\pi_1|_Z$ and $\pi_2|_Z$ are joined by no contiguity chain of any length".** SUPPORTED. PM26b Def. 3.1: "A subcomplex $Z\subseteq K\times K$ is rigid if $\pi_1|_Z\not\simeq\pi_2|_Z$, that is, if no contiguity chain ... of any length".

19. **Line 478: "Proofs omitted here are in the companion note [PM26b]."** PARTLY SUPPORTED.
    - PM26b gives complete proofs of the following.
      - Heredity (Lemma 3.2).
      - The bound (Thm 3.5), including the SAT encoding (Remark "a finite Boolean problem") and the exact hierarchy (paper line 494-495; PM26b Remark "a hierarchy": "this gives $\chi(\mathcal Z_r)=\SCst(K)+1$ for $r\ge|V|^2$").
      - Winding invariance (Lemma "contiguity preserves windings"). The paper only sketches it at lines 508-509.
      - Rigid slices (Prop. "rigid slices").
      - Rigid spheres (Prop. "rigid spheres").
    - Neither PM26b nor the paper proves the following.
      - (a) Rigidity of general closed walks whose projections lie in different contiguity classes (lines 515-518). It is immediate when $Z$ is a cycle subcomplex, but it is not in PM26b.
      - (b) The dunce-hat claim and the "homotopically rigid" claim of Remark 5.5(c) (lines 583-589).
      - (c) The no-dominated-vertex claims of lines 533-537.
    - Suggest narrowing the sentence to "Full proofs of the winding lemma, of the slice and sphere families and of Theorem 5.2 are in [PM26b]".

20. **Lines 578-581: for $\partial\Delta^{n+1}$, "$\Gamma_w$ is the hollow sphere $Z_w$ of [PM26b]".** SUPPORTED.
    - PM26b Prop. "rigid spheres": "put $q_j=(j,w(j))$ ... $Z_w=\{S:\emptyset\ne S\subsetneq Q\}\cong\partial\Delta^{N-1}$ ... $Z_w$ is rigid. The same holds for the transposed spheres".
    - The argument that a non-identity $w$ is not onto matches PM26b Lemma "A non-decreasing map $w:V\to V$ other than the identity is not onto".
    - Indexing differs ($N=n+2$), with no conflict.

21. **Lines 627-628: "the note [PM26b] decides the rigid-sphere family at $k=2$: UNSAT for $n=3,5,7,9$ (six, six, three and two solvers agreeing)".** SUPPORTED numerically, with two caveats.
    - PM26b §5: "$K=\partial\Delta^{N-1}$, $N\in\{5,7,9,11\}$ ... with $k=2$: unsatisfiable. For $N=5$ (all 250 spheres $Z_w$ and transposes) and $N=7$ (all 3430) six solvers agree; for $N=9$ (5298 spheres with $w$ taking at most three values) three solvers; for $N=11$ (15972 such spheres) two."
    - (i) STYLE/precision: for $n=7,9$ only a **subfamily** was decided ($w$ with at most three values), not "the rigid-sphere family". UNSAT for a subfamily still implies the bound, so the conclusion stands; the wording should say "a subfamily".
    - (ii) GAP (disclosure): PM26b says "The results are *computer-assisted*, not reproduced here, and have **no checked proof logs**." The paper's §10, lines 889-893, lists "the rigid-sphere instances of [PM26b]" among the artefacts of the computer-assisted theorems, and singles out only the CP-SAT infeasibilities as "solver outputs without proof logs". The lower bounds $\SCst(\partial\Delta^{n+1})\ge2$ for $n=5,7,9$ in Thm 5.6 rest only on these PM26b runs, since Table 4 has a row only for $\partial\Delta^4$. They should carry the same label.
    - The scripts named in PM26b (`spheres.py`, `spheres_big.py`, `slices.py`, `mob_proof.py` in `opti/scripts/relaxation/`) are public and are in tag `arxiv-v1`.

22. **Lines 635-636: "$\SCst(K_M)=2>1=\TC$ ... (a hand proof is in [PM26b])".** SUPPORTED.
    - PM26b Thm 4.3: "The Möbius band $K_M$ cannot be covered by two contiguity domains ... whatever the length of the contiguity chains". The proof is a hand case analysis on four rigid slices and ten conflicts (Lemma 4.2, Steps 1, A and B).
    - I re-checked the four slices (their second- or first-coordinate sets are empty triangles), the cocycle of Lemma 4.1, five of the ten conflict rows, and the case logic. I found no error.
    - The upper bound comes from the certificate `mobius_k3_sat`, not from the hand proof; PM26b says so too.

23. **Line 723: "the full mod-2 cohomological balance test of [PM26b] agrees on every row where it was run".** **NOT SUPPORTED.**
    - PM26b contains no balance test; the word "balance" does not occur in the file (checked by grep).
    - The test exists only in code: `opti/scripts/relaxation/relax.py` (docstring: "A subcomplex D of the staircase product K x K is *balanced* if, for every class u in H^j(K;Z2), j>=1, the cocycle pr1^*u + pr2^*u restricts to a coboundary on D") and `bal.cpp`.
    - Fix options: cite the script, or add the balance criterion and its proof to PM26b.

24. **Line 890: "the rigid-sphere instances of [PM26b]".** SUPPORTED by PM26b §5, subject to the proof-log caveat of item 21.

**Structural GAP:** PM26b is cited for a hand proof (item 22), for the only evidence for three lower bounds (item 21), and for proofs omitted from the paper (item 19). Yet it is not publicly available anywhere I could find: not on arXiv, not in either GitHub repo, not in the arXiv upload. It describes itself as supplementary to this paper under an older title. Recommendations:
- add it as an appendix or an arXiv ancillary file, or commit it to the public repo and give its URL in the bibitem;
- fix the title it refers to;
- add a URL for PM26 too.

---

## Part C. Results used without citation

Each suggestion below was found with the tools; the identifiers were verified.

1. **Lemma 5.3 = BM12 Prop. 2.7** (see item 13). This is the most important missing attribution.
2. **Line 828: $\TC(S^1\vee S^1)=2$.** None of the cited sources gives it. M. Farber, "Instabilities of robot motion", *Topology Appl.* 140(2-3):245-266, 2004, DOI **10.1016/j.topol.2003.07.011** (arXiv:cs/0205015). Theorem 7.3 there: "Let X be a connected graph. Then TC(X) = 1, if b1(X) = 0, 2, if b1(X) = 1, 3, if b1(X) ≥ 2" (unreduced, so 2 reduced for $b_1=2$). OLGB21 also calls it "the well known equality TC(‖K‖) = 2" without a citation.
3. **Line 161: "its realisation is the staircase triangulation of $\|K\|\times\|K\|$".** G18 ("see for instance [1]") and OLGB21 ("(see [3])") both cite S. Eilenberg and N. Steenrod, *Foundations of Algebraic Topology*, Princeton Univ. Press, 1952, DOI **10.1515/9781400877492** (De Gruyter edition). From memory, the ordered product is in Ch. II; check the source for the exact section.
4. **Line 599: CaDiCaL.** Used without citation. The code calls it through PySAT (`from pysat.solvers import Cadical153` in `rigid.py` and `domain_chain_sat.py`).
   - The CaDiCaL README (github.com/arminbiere/cadical) recommends the CaDiCaL 2.0 tool paper: Biere, Faller, Fazekas, Fleury, Froleyks, Pollitt, CAV 2024, LNCS 14681, 133-152, DOI **10.1007/978-3-031-65627-9_7**. It also mentions a 3.0 paper from SAT'26.
   - The version actually used is 1.5.3.
   - Also cite PySAT: Ignatiev, Morgado, Marques-Silva, "PySAT: A Python Toolkit for Prototyping with SAT Oracles", SAT 2018, LNCS, 428-437, DOI **10.1007/978-3-319-94144-8_26**.
5. **Line 264: "Klein bottle (Cervone)".** Names a person but cites nothing. D. P. Cervone, "Vertex-minimal simplicial immersions of the Klein bottle in three space", *Geom. Dedicata* 50(2):117-141, 1994, DOI **10.1007/BF01265307**. Cannot verify that the 8-vertex triangulation used is the one in that paper; the authors should confirm.
6. **"Császár torus" (Tables 1, 2, 4, 5).** Also uncited. A Crossref query did not find Császár's original 1949 note, so I give no reference; settling this needs a zbMATH/MathSciNet lookup.
7. **Remark 5.5(c), line 583: dunce hat.** Contractible with no free faces. Classical source: E. C. Zeeman, "On the dunce hat", *Topology* 2(4):341-358, 1963, DOI **10.1016/0040-9383(63)90014-4**. I found the reference but did not read it; optional.
8. **Related work (optional).** OLGB21 cites the following two papers, and both define competing or related discrete models.
   - Fernández-Ternero, Macías-Virgós, Minuz, Vilches, "Discrete topological complexity", *Proc. AMS* 146(10):4535-4548, 2018, DOI **10.1090/proc/14122**.
   - Borat, Pamuk, Vergili, "Contiguity distance between simplicial maps", *Turkish J. Math.* 47(2):664-677, 2023, DOI **10.55730/1300-0098.3385**.
   - They are relevant to the claim at line 104 ("almost nothing was known").
9. **MSC codes (lines 90-91).** All five are valid MSC2020 codes, checked with the zbMATH API.
   - 55M30: "Lyusternik-Shnirel'man category of a space, topological complexity à la Farber, topological robotics (topological aspects)". Correct as primary.
   - 68W20: "Randomized algorithms". Fits the annealer.
   - 68T40: "Artificial intelligence for robotics". G18 and OLGB21 use it too.
   - 55U10: "Simplicial sets and complexes in algebraic topology".
   - 90C27: "Combinatorial optimization".
   - Optional additions: 05E45 ("Combinatorial aspects of simplicial complexes", used by both G18 and OLGB21) and 68V05 ("Computer assisted proofs of proofs-by-exhaustion type"), which fits the computer-assisted Theorem 5.6.

---

## Part D. arXiv category

Evidence from the arXiv API (primary category listed first):

| Paper | Categories |
|---|---|
| G18 (1701.07612) | math.AT |
| OLGB21 (2008.13290) | math.AT |
| F03 (math/0111197) | math.AT, math.DG, math.FA |
| FTY03 (math/0210018) | math.AT, cs.RO, math.DG |
| CV17 (1612.03133) | math.AT |
| BM12 (0907.2954) | math.GT, math.AT, math.CO |
| 1905.01440, 2508.07052, 2012.10627 (simplicial complexity / contiguity distance) | math.AT |

arXiv's descriptions of the candidate categories:
- math.AT: "Homotopy theory, homological algebra, algebraic treatments of manifolds".
- math.CO: "Discrete mathematics, graph theory, enumeration, combinatorial optimization ...".
- cs.DC: "fault-tolerance, distributed algorithms, stabilility, parallel computation, and cluster computing".
- cs.DS: "data structures and analysis of algorithms".
- cs.RO: "Roughly includes material in ACM Subject Class I.2.9".

My recommendation:
- **Primary math.AT** is right. The invariant and the whole SC lineage (G18, OLGB21 and later SC papers) are math.AT, and the primary MSC is 55M30.
- **math.CO** is the best cross-list. The new mathematics is combinatorial: rigid subcomplexes, the colouring number $\chi(\mathcal Z)$, the set-cover constant $\rho$, and Barmak-Minian minimality, a paper whose own cross-lists include math.CO.
- **cs.RO** is defensible as a second cross-list, given the motion-planning framing, FTY03's precedent and MSC 68T40. The paper has no robotics content beyond that framing, though.
- **cs.DC** is not recommended. The GPU is an implementation vehicle; the paper makes no contribution to parallel or distributed computing.
- **cs.DS** is marginal. Algorithms are described, but none is analysed.
- math.GT (BM12's primary) is a possible alternative to math.CO.

Line 2 of the source (`% ... Suggested classes: primary math.AT; secondary cs.RO, cs.DC.`) will be visible in the public arXiv source. Update or delete it (STYLE).

---

## Summary of statuses

- **CONFIRMED:** BM12, CV17, F03, FTY03, G18 (no DOI exists), KGV83, OLGB21.
- **METADATA MISMATCH:** ORTools (wrong author pair for CP-SAT; version and year missing).
- **NOT FOUND publicly:** PM26 (no publication, but the file is in the public repo; local file has no author line); PM26b (not public anywhere).
- **NOT SUPPORTED:** line 723, the "balance test of [PM26b]"; no such test is in PM26b.
- **GAP:**
  - Lemma 5.3 does not credit BM12 Prop. 2.7.
  - PM26b is unavailable but carries proofs and evidence the paper relies on.
  - The PM26b rigid-sphere SAT results have "no checked proof logs" but are not labelled as such in §10.
- **PARTLY SUPPORTED:**
  - "González's strict simplicial complexity" (name from OLGB21; G18's invariant is SC^0).
  - "Proofs omitted here are in [PM26b]" (only some are).
  - Line 845 "TC is reduced [F03,FTY03,CV17]" (two of the three sources are unreduced; the wedge value is uncited).
  - Lines 627-628 ($n=7,9$ used a subfamily).
  - Line 536 (needs BM12 Remark 2.4).
