# Pass 1: symbol, hypothesis and dependency tables

Input: `review/paper.numbered.txt` (copy of `arxiv/main.tex` as of commit c57cdaf). Line numbers refer to that file.

## Table A: symbols and terms

| symbol / term | meaning | defined | first used | flag |
|---|---|---|---|---|
| SC_strict(K) | (min # domains covering K×K) − 1, level 0 | 176 | 51 | — |
| TC | Farber's TC, reduced | 95–97 | 72 | — |
| K×K (ordered product) | chains in V×V with both projections in K | 159–161 | 53 | — |
| facet | maximal simplex | 157 | 59 | — |
| star(v) | set of **facets** containing v | 158 | 56 | STYLE: nonstandard (usually the subcomplex); stated, so acceptable |
| cell (s,t) | pair of facets of K | 165 | 165 | — |
| contiguous, ∼ | φ(σ)∪φ'(σ)∈K on facets | 169–171 | 54 | — |
| contiguity chain, L links | sequence of contiguous maps | 172 | 54 | **L reused** for the uncovered-facet set (665, 707–716, 752) — STYLE, two meanings in one table |
| contiguity domain | subcomplex on which π1, π2 are chained | 173–174 | 52 | — |
| c_x | constant map | 194 | 200 | — |
| D(v,w) | star rectangle | 198 | 115 | — |
| ρ(K) | rectangle set-cover number | 211 | 57 | — |
| τ | transversal number | 227 | 241 | **τ redefined**: face in proof (566), empty triangle (514), rung overhead (377) — STYLE |
| d | max star size | 227 | 241 | **d redefined**: dimension at 164 — STYLE |
| F | number of facets of K | 228 | 229 | — |
| state, C | tuple of k chains | 309 | 309 | STYLE: written as a single chain `C=(φ_0,…,φ_{c_max})` though it is a tuple of k chains |
| c_max | chain length in the annealer | 310 | 310 | — |
| b_j(σ), m(σ), pen, E, w_σ, β, γ | annealer energy | 316–323 | 316 | w overloaded (vertex, weights, self-map, winding) — STYLE |
| coverage | # facets with m(σ)=0 | 326 | 61 (implicitly) | — |
| p_track, S, T_0, T_1, M | annealer parameters | 334–359 | 335 | — |
| g, g_max | guided weights | 375 | 375 | — |
| rigid | not a domain | 480–483 | 65 | — |
| 𝒵-avoiding k-cover, χ(𝒵) | | 484–487 | 491 | — |
| heredity | subcomplex of a domain is a domain | 184 | 499 | — |
| u, w_u(f) | Z/2 cocycle, winding | 506–507 | 507 | — |
| C_m | m-cycle | 507 (implicit) | 507 | STYLE: never defined |
| hollow triangle | 3 comparable points, pairs simplices, triple not | 511 | 69 | — |
| slice τ×{c}, essential empty triangle | | 513–515 | 69 | — |
| contiguity class | | 518 | 518 | — |
| dominated vertex, minimal | | 529–532 | 70 | — |
| Γ_w, Γ_w^T | graph of w | 555–559 | 133 | — |
| floor | lower bound; **in domains** in Table 3 (624), **in SC** in Table 5 (844) | 624, 844 | 609 | STYLE/GAP: same word, two units; line 865 mixes them ("floor (4)") |
| dead (facet) | every D_j∪{f} contains a rigid subcomplex | 665 | 707 | — |
| door, open/shut | never defined | — | 713, 731 | STYLE: used as a term without definition |
| rigid-closed | | 731 | 141 | — |
| product-family trap | | 692 | 692 | — |
| \SD, \doi macros | defined, never used | 21, 25 | — | STYLE (dead code) |

## Table B: hypotheses

| result | hypothesis | stated | used in proof | flag |
|---|---|---|---|---|
| standing | K finite, nonempty, connected, ordered vertex set | 156 | connectivity: 199 (edge path); order: 159 | — |
| Thm 3.1 (prod) | v, w vertices; edge path v→w | 197–200 | 207 | uses connectivity (standing) — fine |
| Cor 3.2 | — ; n≥1 | 213 | 220–223 | — |
| Lemma 3.3 | none beyond standing | 227–229 | — | — |
| Thm 5.2 (bound) | 𝒵 a family of rigid subcomplexes | 491 | 500 | converse clause "r ≥ |V|²" used at 500–501 — fine (trivial) |
| Lemma 5.3 (idalone) | no dominated vertex; φ simplicial, φ∼id | 540–541 | 547 | — |
| Thm 5.4 (graphs) | no dominated vertex; w non-decreasing; simplicial; w≠id | 551–553 | 563–573 | all used |
| Rem 5.5(b) | "no domain contains a full row or column" | 582–583 | — | GAP: needs "K without dominated vertices" (stated only implicitly) |
| Thm 5.6 (floors) | computational: Table 3 UNSAT rows; PM26b for n=5,7,9 | 632–641 | 644–648 | GAP: n=5,7,9 rely on computations in an unpublished note |
| Thm 6.1 (maximal) | K ∈ {hemi-icosa, Möbius, torus} | 670–671 | 679–688 | conclusion "no domain of any cover properly contains it" stronger than what is proved (only facet extensions are tested) — GAP |
| Prop 7.1 (icosa) | audited certificate | 758–761 | — | — |

## Table C: dependencies

| result | line | uses | external | used later by |
|---|---|---|---|---|
| Heredity, facet classes | 184–190 | — | — | Thm 5.2, Thm 6.1 |
| Thm 3.1 | 196 | standing hyp. | — | Cor 3.2, star cover method, Table 5 |
| Cor 3.2 | 210 | Thm 3.1 | F03 (TC(S^n)) | Thm 5.6, Table 5 |
| Lemma 3.3 | 226 | — | — | Table 1 only |
| Annealer domain claim | 311–316 | — | — | all annealer certificates |
| Thm 5.2 | 490 | heredity, facet classes | — | Thm 5.6, Sec. 6, Sec. 7 |
| winding invariance | 507–509 | cocycle relation | — | Source 1, Thm 6.1 |
| Lemma 5.3 | 539 | — | BM12 (known; not attributed) | Thm 5.4 |
| Thm 5.4 | 550 | Lemma 5.3 | — | Thm 5.6 |
| Rem 5.5 | 577 | Thm 5.4 | PM26b | — |
| Thm 5.6 | 632 | Thm 5.2, 5.4, Cor 3.2, Table 3 | F03, FTY03, CV17, PM26b | Table 5 |
| Thm 6.1 | 669 | winding / classes, heredity | — | Sec. 6 discussion, Sec. 3 (forward ref at 305) |
| Prop 7.1 | 757 | certificate | — | Table 5 |

No circular dependencies. Forward references: Thm 6.1 is cited at 305 and Sec. 8 (CP-SAT) is cited at 651 before it appears — STYLE, not circular.
Nothing depends on Lemma 3.3 beyond Table 1 (acceptable: it computes ρ).

## Flagged rows

- GAP: Thm 6.1 conclusion ("no domain of any cover properly contains it") is stronger than the witnesses prove (only facet extensions D(v,w)∪{f} are tested).
- GAP: Rem 5.5(b) drops the no-dominated-vertex hypothesis.
- GAP: Thm 5.6 for n=5,7,9 rests on computations reported only in the unpublished note PM26b (scripts are public in `scripts/relaxation/`).
- STYLE: L (links / uncovered set), τ (four meanings), d (two meanings), "floor" (two units), "door" undefined, C_m undefined, state C written as one chain, unused macros \SD, \doi.
- STYLE: Lemma 5.3 is Barmak–Minian's observation (minimal complex ⇒ identity alone in its contiguity class) and should be attributed.
