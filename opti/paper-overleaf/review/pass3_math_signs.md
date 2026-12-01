# Pass 3: signs of mathematics not understood

Paper: `review/paper.numbered.txt`. Line numbers below refer to that file.

Sources consulted:
- the companion notes `~/Downloads/rigid_note/rigid_subcomplexes.tex` [PM26b] and `opti/mobius_sc_strict.tex` [PM26];
- `opti/scripts/relaxation/complexes.json` (the facet lists);
- `opti/scripts/rigid_analysis/{rigid.py,cegar_cover.py}`;
- `opti/scripts/rigid_analysis/certificates/*`;
- `opti/src/independent_check.py`.

Every computation I ran took under 2 minutes, using the numpy/pysat site-packages of `default_env` under `/usr/bin/python3.12`. Some checks used the paper's own `rigid.py`. Others used independent brute-force code that I wrote (BFS over all closed walks).

Labels: **ERROR** means a definite mistake. **GAP** means the claim may be true but is not justified. **STYLE** means the claim is correct but misleading or poorly presented.

---

## A. Findings

### E1. ERROR: "every rigid piece found is also homotopically rigid" is false (Klein bottle, hemi-octahedron)

> l. 930–932: "Every rigid piece found is also homotopically rigid, so the level-$0$ excess on these complexes is a resolution effect"

Remark (c) (l. 586–589) checked only the graphs $\Gamma_w$. It did not check the rigid walks. The paper's own class counts already rule the claim out:

> l. 520–523: "the $3$-walks of the Klein bottle fall into $11$ classes but its $4$-walks into $6$ … the hemi-octahedron has $25$ classes of $3$-walks and $2$ of $4$-walks"

**Why this forces homotopic rigid pairs.** Precomposing a 3-walk with the degree-1 collapse $C_4\to C_3$ preserves its free homotopy class. Contiguity classes are contained in homotopy classes. So 3-walks realise at most 6 free homotopy classes on the Klein bottle, and at most 2 on the hemi-octahedron. Hence some pairs of contiguity-inequivalent 3-walks are homotopic.

**These pairs do occur in the paper's family.** I ran `rigid.rigid_walks(P,3)` and tested each rigid hollow triangle: do its degenerated projections $(a,b,c,c)$ lie in the same 4-walk class?
- Klein bottle: 10 of the 2852 rigid 3-walks have homotopic projections.
- Hemi-octahedron: 12 of 596.
- Hemi-icosahedron, hemicube, torus: 0.

**Explicit Klein example.** Take the grid points $(0,1),(2,3),(5,6)$.
- The pairs are simplices: $\{0,2\},\{0,5\},\{2,5\},\{1,3\},\{1,6\},\{3,6\}$ are all edges.
- The triple is not a simplex: $\{0,2,5\}\notin K$.
- The projected walks $0,2,5$ and $1,3,6$ are not contiguity-equivalent as maps $C_3\to K$. My independent BFS confirms this.
- Yet their degenerations are joined by the 8-link chain
  `(0,2,5,5) (0,2,2,5) (0,0,2,5) (5,0,2,5) (5,0,2,2) (5,0,0,4) (7,7,0,4) (1,3,0,4) (1,3,6,6)`.
- So $\pi_1|_Z\simeq\pi_2|_Z$: the triangle is combinatorially rigid but not homotopically rigid.

**Hemi-octahedron example.** The walks `(3,5,8,8)` and `(3,6,7,7)` are joined in 4 links.

**Impact.** The lower bounds still hold, because these pieces are combinatorially rigid. The interpretive conclusion at l. 931–932 does not follow.

**Check.** For every rigid walk in each family, test whether its two degenerated projections share a contiguity class of $(m{+}1)$-walks. Either drop the sentence, or restrict it to $\Gamma_w$ on the complexes actually checked.

### E2. ERROR: the abstract's "every uncovered facet … closes a rigid subcomplex in every domain" contradicts Table audit

> l. 75–77: "on these surfaces and on $\partial\Delta^4$ every uncovered facet of a stalled state closes a rigid subcomplex in every domain"

"These surfaces" refers to the list at l. 73–75: Möbius band, torus, hemi-icosahedron, hemicube. Table audit says otherwise:

| State | Quote | Line |
|---|---|---|
| hemi-icosahedron | "$54/56$" | 708 |
| hemi-icosahedron | "$200/202$" | 709 |
| hemicube | "$27/28$" | 710 |
| Möbius band | "$0/2$" | 714 |
| Möbius band | "$0/1$" | 715 |

No torus stall is audited at all. Only `rp2_k5_hybrid`, `klein_k8_r1` and the three `s3_k2` states are 100% dead.

The body itself hedges this as "(almost) every door" (l. 731). The intro and l. 732 then still claim that each such state "is a dead end of any search" (see G5).

**Check.** Rewrite the abstract to match the table, e.g. "all but at most two uncovered facets, on the hemi-icosahedron, hemicube and Klein stalls".

### E3. ERROR: the abstract claims every cover is independently audited, but the body says three are not

> l. 80–81: "Every cover reported is verified link by link by an auditor sharing no code with the search."

The body contradicts this twice:

> l. 886–887: "The hemicube, hemi-octahedron and hemi-dodecahedron covers pass only the internal verifier"

Table surfaces likewise marks them "internal" (l. 833–835). This affects a headline bound: "$\SCst\le6$" for the hemicube (abstract l. 75, Thm floors l. 638).

**Check.** Qualify the abstract sentence, or extend `independent_check.py`. It currently picks $K$ by facet count (`detect_k`, l. 800ff), and the hemicube's 864 facets collide with the cube's.

### E4. ERROR: the abstract omits the hypothesis $w\neq\mathrm{id}$

> l. 70–71: "the graph of every order-preserving simplicial self-map is rigid"

The graph $\Gamma_{\mathrm{id}}$ is the diagonal. There $\pi_1=\pi_2$, so it is a domain (0 links) and not rigid. Theorem graphs (l. 553) correctly assumes $w\ne\mathrm{id}$.

**Check.** Add "other than the identity".

### E5. ERROR: the synthesis in §11 misdescribes the Klein bottle, and its "shared property" is shared by $S^2$ too

> l. 925–929: "The property shared by the odd spheres and the stalling surfaces is minimality … What separates them from $S^2$ is that the colouring number of their small rigid pieces exceeds $\TC+1$"

The Klein bottle is a stalling surface: `klein_k9_v4` is $41/42$ (l. 711), and §6 (l. 730) calls it rigid-closed. Yet its floor equals $\TC+1$:

> l. 615: "Klein bottle & $94\,540$ & $1\,194$ & $5$ & $5$ & …"

So the colouring number does not exceed $\TC+1$ there.

Minimality also does not separate anything. `rigid.py info` reports "dominated vertices: none" for the cube, the icosahedron and $\partial\Delta^3$. Remark (d) (l. 590–591) says the same for all complexes of Table rho.

**Check.** Restrict the sentence to the complexes with bold floors.

### E6. ERROR: the cube triangulation is not flag

> l. 626: "The family proves nothing on the two flag triangulations of $S^2$."

The cube in `complexes.json` has the empty triangle $\{0,2,7\}$:
- its edges $02\subset[0,1,2]$, $27\subset[2,3,7]$ and $07\subset[0,3,7]$ are all present;
- $\{0,2,7\}$ is not a facet;
- `Complex.empty_triangles()` returns `[(0,2,7)]`.

Of the two complexes meant here, only the icosahedron is flag. (The cube's empty triangle is inessential, which is consistent with "rigid walks 0".)

**Check.** Replace "flag" with "simply connected" or "these two".

### E7. ERROR: the open problem is stated for all odd $n$, but it fails at $n=1$

> l. 938–939: "and $\SCst(\partial\Delta^{n+1})=2$ for all odd $n$, known for $n\le9$."

For $n=1$, $\SCst(\partial\Delta^2)=1$ (l. 391, l. 827).

**Check.** Write "odd $n\ge3$".

### E8. ERROR: the hemi-dodecahedron is put in the wrong class of stall, and its door count is wrong

> l. 734–736: "On the icosahedron, the hemi-dodecahedron and the M\"obius $149$-states the doors are \emph{open} … the exact method of the next section settles what the annealer could not."

Table audit gives, for `hemi_dodeca_k6_v2`, "$6/22$" dead and exact completion "none (doors in four domains)" (l. 713). So the exact method did not settle it.

The count "four" is also wrong. `certificates/audits_rest.txt` l. 50 lists the open doors (facet, open domains): `(102,[5]) … (978,[2]) (1056,[2,3]) (1686,[1]) … (1841,[3]) (1915,[0])`. That is five domains: $\{0,1,2,3,5\}$.

`mobius_seed_999` ($0/2$ dead, completion "none", l. 714) fits neither of the "two kinds" (l. 729).

**Check.** Reclassify these states, and recount the domains from the audit output.

### E9. ERROR (minor): the comparison "smaller than any member of the hand-built families" is false; "non-domain" is misused

> l. 785–787: "it learns minimal non-domain sets of $3$ to $25$ facets, smaller than any member of the hand-built families"

No facet of $K\times K$ can contain two edges of a hollow triangle: such a facet would contain all three points, and so the triple. Hence the smallest facet set containing a hollow-triangle member has exactly 3 facets. A 3-facet learned set is therefore not smaller.

The learned sets are also only "no chain of $\le L$ links" sets (l. 776–779). Definition rigid (l. 480–483) makes "non-domain" a chain-length-free notion.

**Check.**
- Say "sets of 3 to 25 facets containing no member of the families".
- Call them "non-$L$-domain sets".
- Optionally test the small ones chain-length-free, by brute-force contiguity components of the maps $\langle B\rangle\to K$.

---

### G1. GAP: Theorem maximal claims more than its proof gives

> l. 675–676: "every star rectangle $D(v,w)$ is a \emph{maximal} contiguity domain: no domain of any cover properly contains it."

The proof only adjoins facets $f$ of $K\times K$ (l. 671–672). A subcomplex $D\supsetneq D(v,w)$ can differ from $D(v,w)$ by lower-dimensional simplices only, for example one edge of $K\times K$ outside $D(v,w)$. Domains are arbitrary subcomplexes (l. 173), and nothing in the witnesses rules such a $D$ out.

The abstract repeats the claim (l. 77–79).

**Check.** Either:
- state maximality among facet-generated domains, which is all the annealer and the facet-class reduction need; or
- run `domain_chain_sat` on $D(v,w)\cup\{e\}$ for each edge $e\notin D(v,w)$.

### G2. GAP: the "product-family trap" paragraph does not follow from the energy or from Theorem maximal

> l. 693–698: "the rectangle chains $\pi_1\sim c_v\sim\pi_2$ carry no defect penalty … is therefore a strict local maximum of coverage under all single-chain moves."

**"No defect penalty".** The energy's second term is $\gamma\sum_j\sum_\sigma b_j(\sigma)$ over all facets (l. 321). A rectangle chain has $b_j(\sigma)\ge1$ on every facet outside $D(v,w)$.

**"Strict local maximum".** Maximality only rules out a move with $D'\supseteq D_j\cup\{f\}$. It does not rule out an exchange that loses private facets of $D_j$ and gains uncovered ones. "Strict" also fails literally, because changing a chain value at a grid point outside $\mathrm{Dom}$ leaves coverage unchanged.

**The state is not five rectangles.** Its domain sizes are [150, 150, 141, 150, 150] (`certificates/completions.txt`), so one domain is not a rectangle.

**Check.** Either prove "every single-chain move does not increase coverage" by enumerating moves on the archived state, or weaken the sentence.

### G3. GAP: the UNSAT results behind Theorem floors have no proof certificates

> l. 601: "an UNSAT row is a theorem for chains of every length"
>
> l. 628: "UNSAT for $n=3,5,7,9$ (six, six, three and two solvers agreeing)"

The archived artefacts are solver logs, for example `bound_rp2.txt`: "k=4: UNSAT => SC_strict(K) >= 4 [19576 rigid subcomplexes, 7301 vars, 27.6s]". No DRAT/LRAT proof is mentioned. Yet l. 892–893 holds CP-SAT to exactly this standard: "solver outputs without proof logs and are labelled as such".

The hardest claims of the paper (hemicube 486 s, Klein 911 s, $\partial\Delta^{10}$) rest on the least-documented step.

The family construction itself is sound as far as I checked: my independent brute force reproduced every class count quoted at l. 520–525.

**Check.** Emit DRAT (CaDiCaL `--proof`), check it with drat-trim or cake_lpr, and archive the checked proofs. Alternatively, label these rows like the CP-SAT ones.

### G4. GAP: "16 of 49" is unsupported as a non-maximality claim

> l. 691: "On the hemicube $16$ of $49$ rectangles are maximal, on the Klein bottle $4$ of $64$."

As written this asserts that the other 33 and 60 are not maximal. The paper does not say whether that was shown, by an explicit chain on $D(v,w)\cup\{f\}$, or merely that no hollow-triangle witness was found. The authors' notes (`experiments/rigid_stall_analysis.md` l. 129) give no method either.

**Check.** Exhibit a chain for one facet of each non-maximal rectangle, or rephrase as "witnessed maximal".

### G5. GAP: the "exact completion" column cannot support "dead end of any search"

> l. 724–725: "The last column is the exact decision of Section~\ref{sec:exact} for $D_j\cup L$ over all $j$."
>
> l. 732: "the state is a dead end of any search"

Adding all of $L$ to one domain must fail whenever even one dead facet exists, since $D_j\cup L\supseteq D_j\cup\{f_{\rm dead}\}$. So "none" in rows 708, 710, 711 and 713 carries no information about the open doors. For example, facet 828 is open into domain 5 on the hemicube, and facet 1207 into domain 4 on Klein (`audits_rest.txt` l. 5, 20).

For `mobius_seed_999`, putting both leftovers into one domain does not test placing them into different domains.

**Check.** For each open door $f$ and each open domain $j$, decide $D_j\cup\{f\}$. For two-facet leftovers, also test the split placements.

### G6. GAP (minor): Lemma rows (counting bounds) does not determine $\rho$ by itself

> l. 240–242: "The lemma computes $\rho$ outright for the simplex boundaries, the hemi-icosahedron ($\rho=6$) and the icosahedron (… so $\rho\ge24$, attained)."

The lemma's upper bound is $\tau^2$ (4, 9 and 36 here), so attainment needs an explicit $R$:
- simplex boundaries: Cor. rho;
- hemi-icosahedron: the diagonal works, because any two facets of $\mathbb{RP}^2_6$ meet, but the paper does not say so;
- icosahedron: CP-SAT.

I re-checked $\rho$ by SAT with a cardinality constraint (SAT at $\rho$, UNSAT at $\rho-1$) for cube 8, hemicube 7, hemi-octa 9, torus 11, Klein 12 and hemi-icosa 6. For hemi-dodecahedron 15 I only checked SAT at 15. Icosahedron 24 timed out at 50 s.

**Check.** Say "with an explicit $R$ (file …) the lemma's lower bound is attained".

---

### S1. STYLE (tautology): the converse half of Theorem bound

> l. 494–495: "For $r\ge|V|^2$ the family of all rigid subcomplexes with at most $r$ vertices gives $\chi=\SCst(K)+1$ exactly."
>
> l. 500–501: "Conversely, if no class contains any rigid subcomplex, each class is itself a domain."

**It is correct.** $\langle\mathcal F_j\rangle$ has at most $|V|^2$ vertices, so if it were not a domain it would be a member of the family contained in itself. But Definition rigid makes "rigid" the same thing as "not a domain" (l. 483). So the statement says: "the colouring number for the family of all non-domains is the least number of domains". That is a restatement of the definition of $\SCst$, not a decision procedure: the family is exponential, and membership is itself the domain question. The first half is likewise heredity restated (l. 184–185).

The converse is never used. The companion note presents it, correctly, as a remark ("a hierarchy", PM26b l. 306–318).

**Check.** Demote it to a remark.

### S2. STYLE / known result: Lemma idalone is Barmak–Minian's, and Theorem graphs is a corollary; "new here" (l. 134)

Lemma idalone (l. 539–548) is, from memory, the basic lemma of Barmak–Minian [BM12]: on a minimal complex, a simplicial map in the contiguity class of the identity is the identity. I recall it sits near their result that minimal complexes are strong homotopy equivalent iff isomorphic; check the source for the exact numbering. The authors' notes say the same: `experiments/rigid_stall_analysis.md` l. 55, "The lemma is the basic fact of Barmak–Minian's theory".

The paper cites [BM12] only for the word "minimal" (l. 532). Theorem graphs is then one line: transport the chain to $\mathrm{id}\sim\dots\sim w$ and apply BM12.

The new source is also not needed for any surface bound in the paper. With `rigid.py bound … --no-graphs` I get:
- Möbius band: $k=2$ UNSAT;
- hemi-icosahedron: $k=4$ UNSAT (16.6 s);
- torus: $k=3$ UNSAT.

These are exactly the bold floors. On $\partial\Delta^{n+1}$ the graphs are PM26b's spheres (Remark (a)). The hemicube was not tested (486 s).

**Check.**
- Credit BM12 for the lemma.
- Re-run the hemicube and Klein bounds with `--no-graphs`.
- State which rows of Table floors actually require Source 2.

### S3. STYLE: computer checks of facts the paper already proves

**Remark (c)** (l. 586–589): "checked: no exception among $3891$ maps …". On a closed pseudomanifold this is automatic:
- a non-decreasing $w\ne\mathrm{id}$ is not injective (PM26b Lemma notonto);
- so it misses a vertex, and with it every facet at that vertex;
- so its mod-2 degree is 0.

**Remark (d)** (l. 589–592): "We verified by brute force that $\mathrm{id}$ is alone in its contiguity class on all eleven complexes". This is Lemma idalone applied to complexes already shown to have no dominated vertex.

Two smaller points in Remark (d):
- Table rho has 12 rows, not 11.
- "a cone or a path has $27$ or $4$ maps contiguous to the identity" does not say which cone or path. The numbers fit $\Delta^2$ ($3^3$) and $\Delta^1$ ($2^2$); cannot verify.

For the Möbius band, which is not closed, I checked by computer that all 75 maps induce $0$ on $H_1(K_M;\mathbb Z)$. So the claim of Remark (c) holds there too.

### S4. STYLE: "says nothing about longer chains" is overstated

> l. 476–477: "even a solver infeasibility for chains of at most $L$ links, says nothing about longer chains."

A shortest contiguity chain visits distinct maps, so it has at most $N-1$ links, where $N$ is the number of simplicial maps $D\to K$. An infeasibility at $L\ge N-1$ is therefore conclusive, and $\SCst$ at level 0 is trivially decidable. The real obstacle is size, not "every length". This also affects the framing at l. 53–55.

**Check.** Add one sentence on the a-priori bound.

### S5. STYLE: "minimality" is a vacuous shared property

> l. 137–139: "shows that the odd spheres and the surfaces share one combinatorial property, minimality"

Every closed pseudomanifold has no dominated vertex, and so does every complex without free faces (l. 536–537). That includes the even spheres, the cube and the icosahedron.

Related: the reason given at l. 537, "since deleting a dominated vertex is a strong collapse", is indirect. The direct argument: if $v$ is dominated by $v'$ and $\sigma\ni v$ is a facet, then $\sigma\setminus\{v'\}$ is a free face.

### S6. STYLE: notation that changes meaning

| Symbol | Meanings, with lines |
|---|---|
| $\tau$ | transversal number (227, Table rho); empty triangle (514); rung overhead "$\tau\approx40$ s" (377); a face of $\sigma$ (566) |
| $d$ | dimension (164: "$\binom{2d}{d}$"); max star size (228); in Table rho, $d=n+1$ for the $n$-dimensional $\partial\Delta^{n+1}$ |
| $L$ | number of links (171, 741); set of uncovered facets (664). Both meanings collide in Table audit (column "$\lvert L\rvert$" next to "none ($L\le12$)", l. 707) and in l. 752–753 ("$D_j\cup L$ … at $L=8$") |
| $w$ | vertex in $D(v,w)$; self-map in $\Gamma_w$; weight $w_\sigma$; winding $w_u$ |
| $c$ | constant map $c_x$; slice level $\{c\}$; fit constant $c\,t^{0.8}$; $c_{\max}$ |
| "floor" | in domains in Table floors ("``floor'' is in domains", l. 624); a bound on $\SCst$ in Table surfaces (l. 843–844). The values differ by 1 in every row |
| state | "a tuple of $k$ chains $C=(\varphi_0,\dots,\varphi_{c_{\max}})$" (l. 309) names one chain, not a tuple |

### S7. STYLE: "three triangulations of $S^2$" names two different trios

- Table rho caption, l. 273–274: "Three triangulations of $S^2$ carry $\rho=3,8,36$". That is $\partial\Delta^3$, cube, dodecahedron.
- l. 857–859: "$\rho$ runs $3,8,24$". That is $\partial\Delta^3$, cube, icosahedron.
- The paper actually treats four triangulations of $S^2$ (Table surfaces l. 829, 838–840), while the intro (l. 108) says three.

### S8. STYLE: where the star bound is sharp is understated

- l. 853–854: "$\SCst=\TC$ on … the even spheres up to $S^6$". Cor. rho gives this for all even $n$.
- l. 288–289: "closes exactly where a lower bound rises to meet it (even spheres)". The bound $\rho-1=2$ is also sharp for $n=3,5,7,9$ by Thm floors.
- l. 305–306: the retrospective explanation ("Theorem maximal … on several surfaces") is offered for near-rectangle freezes on $\partial\Delta^3$ (l. 296–298), where Theorem maximal is not claimed.

### S9. STYLE: the worked witness (l. 684–688) is correct, but "the facet" is ambiguous

I checked every part against `complexes.json` (`rp2`):
- $\{0,4,5\}$, $\{2,3,5\}$, $\{0,1,2\}$ and $\{0,1,5\}$ are facets.
- $\{0,2,5\}$ is not a facet, and it is $\mathbb Z_2$-essential. All 10 empty triangles of this complex are.
- Edge $(0,0)(0,2)$ lies in a facet over the cell $(\{0,1,2\},\{0,1,2\})\subset D(1,1)$.
- Edge $(0,0)(5,5)$ lies in a facet over $(\{0,1,5\},\{0,1,5\})$.
- Edge $(0,2)(5,5)$ joins the corners of the cell $(\{0,4,5\},\{2,3,5\})$, so it lies in all six facets over that cell.
- The certificate entries for facets 216–220 list exactly this triangle. For facet 221 the certificate uses a different triangle, $(0,0),(0,2),(0,5)$.

So the witness is valid. But "the facet over" should read "any of the six facets over".

### S10. STYLE: the lazy solver's "proves $k=2$ impossible … at once" restates Table floors

> l. 782–783: "proves $k=2$ impossible on $K_M$ and $\partial\Delta^4$ at once"

The outer SAT already contains the rigid families (`cegar_cover.py` docstring: "the classes must avoid every known rigid subcomplex"). Those families are UNSAT at $k=2$ (Table floors). So this is the same unconditional result again, not independent evidence. It also contradicts l. 779, "UNSAT is a statement for chains of at most $L$ links".

### S11. STYLE / reproducibility: a stale certificate log contradicts Table audit

`certificates/audits_rest.txt` l. 91–97 records, for `s3_k2_v2_point`:

> "leftovers whose addition to EVERY domain closes a rigid subcomplex: 0/40" … "witness kinds: {}"

Table audit (l. 716) says $40/40$. Re-running `rigid.py audit s3 results/s3_k2_v2_point/summary.json --walks 3` with the current code gives 40/40. So the archived log is stale.

**Check.** Regenerate `audits_rest.txt` before tagging.

### S12. STYLE (minor)

- **Thm floors.** It lists "$4\le\SCst(\text{Klein})$" (l. 640) as computer-assisted, but this lower bound is $\TC$ itself [CV17].
- **[PM26].** Its title, "… is $2$" (l. 987–988), conflicts with l. 653–654 ("previously conditional on chains of at most $8$ links"). PM26's own Corollary says "Within the class of planner systems with chains of at most $L^\ast$ links".

---

## B. Checks that passed (no finding)

**Facet counts.** $|K\times K| = F^2\binom{2d}{d}$ matches in every case:

| Complex | Count | Complex | Count |
|---|---|---|---|
| $\partial\Delta^2$ | $9\cdot2=18$ | wedge | $25\cdot2=50$ |
| $\partial\Delta^3$ | $16\cdot6=96$ | Möbius band | $25\cdot6=150$ |
| $\partial\Delta^4$ | $25\cdot20=500$ | hemi-icosahedron | $100\cdot6=600$ |
| $\partial\Delta^5$ | $36\cdot70=2520$ | cube, hemicube | $144\cdot6=864$ |
| $\partial\Delta^6$ | $49\cdot252=12348$ | Klein, hemi-octahedron | $256\cdot6=1536$ |
| $\partial\Delta^7$ | $64\cdot924=59136$ | hemi-dodecahedron | $324\cdot6=1944$ |
| $\partial\Delta^9$ | $100\cdot12870=1287000$ | torus | $196\cdot6=1176$ |
| | | icosahedron | $400\cdot6=2400$ |
| | | dodecahedron | $1296\cdot6=7776$ |

**Two-rectangle plateaus.** On $\partial\Delta^{n+1}$, two rectangles $D(v,w)$, $D(v',w')$ with $v\ne v'$ and $w\ne w'$ miss exactly 2 cells. That gives:
- $14\cdot6=84$ (l. 402);
- $23\cdot20=460$;
- $34\cdot70=2380$ (l. 860–861).

**Domain sums.** All 9 rows of Table annealer add up to the facet count. Also $819+728+629+224=2400$ (l. 759–760).

**Table rho.** I recomputed $\tau$, $d$, $F$, $\lceil\tau F/d\rceil$ and $\tau^2$ by brute force; all match. The $\rho$ values I re-checked are listed in G6.

**Theorem maximal witness counts.**
- $36\cdot450$: each $D(v,w)$ has $25\cdot6=150$ facets, and $600-150=450$.
- $25\cdot96$: $150-54$.
- $49\cdot960$: $1176-216$.
- All 2400, 16200 and 47040 witness pairs are separated by a $\mathbb Z_2$ class. So "each witness is a hand proof by the winding argument" holds, even for the torus and Möbius band, where the contiguity classes are integral.

**Rigid graph counts.** The number of non-decreasing simplicial $w\ne\mathrm{id}$, times 2, gives every "rigid graphs" entry of Table floors: 150, 250, 362, 900, 1194, 686, 2056, 2042, 844, 7782. It also matches Remark (c)'s 3891/597/181.

**Rigid walk counts.** Möbius 4684, $\partial\Delta^4$ 0 and hemi-icosahedron 19214 reproduce.

**Contiguity class counts.** My independent brute force gives Möbius 3/3, hemi-icosahedron 2/2, torus 7, Klein 11/6, hemi-octahedron 25/2 (3-/4-walks), and 1 for the icosahedron and the cube.

**Other arithmetic.**
- $4\tau=160$ s $\approx2.7$ min, which is also the optimum of $t^{0.8}/(t+\tau)$.
- $2602/7776=33.5\%$.
- The private facets of the sixth diagonal rectangle on $\mathbb{RP}^2_6$ number $10$ cells $\times6=60$.

**Short proofs.** Thm prod, Cor. rho (both halves), Lemma rows, Lemma idalone, Thm graphs and the winding-invariance argument (l. 507–509) are correct as written.
