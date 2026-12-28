# PC-091188. Result, proof order and scope

## Result

For the unrestricted pore class in the question, the proof gives a positive finite constant \(J\) with
\[
  S(L)\longrightarrow J,\qquad
  \lim_{C\to\infty}\liminf_{L\to\infty}S_C(L)
  =\lim_{C\to\infty}\limsup_{L\to\infty}S_C(L)=J .
\]
Here \(J\) is the supremum in Zhang and Cui, #10683 §4 over compact junction modifications of three unit pipes. In the units of the question this gives
\[
 k_{\rm opt}=\frac{\phi^2}{72\pi}
      +\frac{J}{72\pi\sqrt{3\pi}}\phi^{5/2}
      +o(\phi^{5/2}).
\]
No numerical evaluation of \(J\), rate, or existence of an optimal junction is required by the statement or asserted here.

## Source and scope check

The problem statement follows [PC-91188 / issue #10683](https://github.com/OpenRSI-Foundation/physics-commons/issues/10683) (zero prior submitted solutions).

| Question condition | Where it is used |
|---|---|
| Flat cubic torus, arbitrary real \(L>10\) tending to infinity | GLOBAL §§1–2. The partition works for all sufficiently large real \(L\), since the lengths of its intervals can vary. |
| Arbitrary open pore of volume \(3\pi L\) | GLOBAL (G2) for the upper bound. Exact restoration below for the lower bound. Empty feasible classes make no contribution to the supremum. |
| Signed permutation symmetry about zero | GLOBAL §§1–3. The midpoint translation commutes with every such permutation modulo \(L\). GLUE §5 restores the full group by taking a finite union of images. |
| Zero extension and \(H^1_0\) closure before imposing divergence | GLOBAL §1 takes the minimizer in this affine space. LOCAL and AXIS only need section support and Sobolev regularity. GLUE §5 checks the closure at the new seams. |
| Distributional incompressibility and prescribed integral \(Le_1\) | GLOBAL §§1,3–5. Full-period section fluxes are \(1,0,0\). The other two columns come from symmetry of the same pore. |
| No imposed tube radius, connectivity, smoothness or topology | LOCAL (L1) and AXIS (A1) apply to arbitrary sections. The global mass outside the three selected axes is a conclusion in (G6). |
| Fixed envelope \(C\) before the inner limit | A single fixed compact junction supplies one fixed admissible \(C\) for all large \(L\). The unrestricted upper bound uses a separate growing cut and never exchanges these limits. |
| Finiteness and coefficient at order \(\phi^{5/2}\) | GLOBAL (G3), (G7), (G1), and the expansion above using \(L^{-1}=\sqrt{\phi/(3\pi)}\). |

## Proof order

1. Zhang and Cui's proposal #10683 §§2–5 defines the cost and proves the lower bound. Its original upper bounds concern restricted geometries. No numerical estimate or program from the proposal is needed here.
2. LOCAL.md f1fef2f2184f proves the reflected-box estimate (L1). The strict constant comes from a Euclidean section inequality after coordinate compression and recovery of the original tilted sections. AXIS.md 024c524c50b6 proves the independent fixed-axis estimate (A1) with energy and area remainders. Its level integration uses the coarea argument also given in #10683 §17.
3. GLOBAL.md 2f2011800bb4 combines these two bounds. Reflected sections and random boundary placement give (G3)–(G4). The near-equality classification and total cost select one common center. The outer flux bound gives (G7) without an endpoint loss. Section 5 produces the six traces.
4. GLUE.md b511ef877fd1 proves the compact continuation independently from these trace hypotheses. GLOBAL §5 applies it to obtain the unrestricted limsup. The independent checks are in GLUE-REVIEW.md and audit/REVIEW_LOCAL_GLOBAL.md. The latter checked the original LOCAL and AXIS versions. Subsequent clarifications specified the order of the two limits and the absolute lower bound for \(b_0\).

For completeness, given a fixed junction let \(\delta\) be its volume excess over \(3\pi T\) and \(F\) its saving \(T-E/g\) in large \(Q_T\). Scale lengths by \(s\) and velocity by \(s^{-2}\), crop and periodize. The exterior profiles already match on both sides of each periodic seam and carry the correct fluxes. The volume is \(3\pi Ls^2+\delta s^3\). The root giving exact volume satisfies \(s=1-\delta/(6\pi L)+O(L^{-2})\). The energy divided by \(g\) is \(s^{-3}(L/s-F)\), so the saving tends to \(F-2\delta/(3\pi)\). One fixed envelope contains this family. Taking the supremum proves the ordered lower bound. With the ordinary pipe union and the straight axial profile, \(\delta<0,F=0\), so positive savings exist for all large \(L\).

The new result is the upper bound without geometric restrictions, obtained entirely by analytic estimates. The checks above do not include a formal proof assistant run, a new literature search or replication of the optional numerical lower bound.
