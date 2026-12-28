# Independent checks on the localization estimates for PC-091188

This record concerns LOCAL.md f149282c5592 and AXIS.md e26fa134520c
in the neighboring PC91188 directory. The original interface and
functional are from Zhang and Cui #10683 §§2–6. GLOBAL is separate.

## LOCAL

I checked the cost of the three columns and the coordinate compression. The section minimization over area is
\[
 \frac{\pi}{24}\frac{8\pi u^2}{a^2}+\frac{2a}{3\pi}
 \ge |u|^{2/3},
\]
with equality at \(a=\pi|u|^{2/3}\). Applying it to a cutoff modulus
also controls the error from a belt, since \(\min(1/2,u)\le u^{2/3}\).
The scaled Sobolev absorption costs \(O(R^{-4/3})\) when \(M\le20R\).
The discarded part of each coordinate has length at most
\(2m_R/\Lambda\) and the retained variation projects with density
bounded by \(\Lambda^{3/2}\). Distributional differentiation of the
original profile has the positive sign of (L3). The compressed profile
equals the original one at the retained points by monotone substitution,
since the positive-length constant fibers are countable and their
derivative vanishes a.e. The compact support and variation control give
the required \(L^1\) convergence by BV compactness.

For §3, the powers of the vector masses of subrectangles are subadditive.
Refinement gives the uniform sum by monotone convergence.
A sequence of large cells shrinking onto a point makes it an atom of
variation at least as large as the threshold. This yields atomicity
using the variation sum and the \(1/3\)-power estimate for the small
cells. At a pair of selected atoms the tent test loses at most a quarter
of its main term to each time's other atoms. The bound on its derivative
uses only the projected current variation, by divergence. Thus a
countable collection of Lipschitz graphs suffices. The tangent statements
for the three measures hold by differentiation against the separate
finite-length pieces. Other disjoint pieces and singular parts give
zero density at almost every point of each piece.

For §4, write \(e_R=\max_i\|F_{i,R}-F_i\|_\infty\) on the fixed box.
The area formula on the graphs at points where \(\tau_i\ne0\) allows
one to exclude any null set of projected values. In particular \(F_i\)
has a unique preimage at \(y_i\) and the left inverse \(G_i\) has
finite derivative there, at least one. The right endpoint of every
neighboring fiber is the right limit of the same left inverse. Its
first-order expansion therefore has the same error modulus, up to
doubling the radius in that modulus. For \(e_R\le l\) and
\(|F_R(z)-y|\le l\) this gives
\[
 \left|\frac{\tau\cdot z-s_0}{l}
  -\sum_{\tau_i\ne0}\tau_iG_i'(y_i)\frac{F_{i,R}(z_i)-y_i}{l}\right|
  \le C_y\big(\omega_y(4l)+e_R/l\big),
\]
where \(\omega_y(l)\to0\). The derivative of the profile in the new
variable \(u\) is the pushforward of the old derivative, with no extra
factor \(l\). Replacing the test argument before pushing forward costs
at most the displayed bound times the test Lipschitz constant times
\(C V_R(\overline B_l(y))/l\). The latter measure ratio remains bounded
in the sequential limits. Thus the errors vanish in the sense
\(\lim_{l\downarrow0}\limsup_{R\to\infty}\). For a fixed \(l\) there
is no need to assert convergence of the original tilted traces. The
linearized tests converge first by weak convergence, then by tangency.
The derivative limit on a test \(\psi\) equals
\[
  m\int \psi(\gamma t)\,\partial_\tau\varphi(t\tau)\,dt.
\]
The compactly supported primitive is \(m\varphi((u/\gamma)\tau)\).
In particular the resulting cost contains the factor \(\gamma\ge1\).
Closed-ball upper bounds and BV compactness justify passage in the
\(2/3\) power. Finally \((\sqrt3/2)^{1/3}+3/\Lambda<.99\), as required.

## AXIS

In (A2) the low levels obey \(q/P^2\le4\pi/80^2<1/(8\pi)\).
For monotone \(q\) the integral of \(q(-q')\) ignores singular drops,
so the upper bound by half the difference of squares remains valid.
The endpoint values for the superlevel sets use right continuity.
A component reaching a coordinate of modulus at least 100 while having
width at most 40 is disjoint from its reflected counterpart. The
coefficient loss for the upper levels follows by summing
\(A_j(q-A_j)\). In total
\[
 \tfrac12(A^2-q^2+qw)\ge \tfrac14 A W,
 \qquad 0\le w\le q\le A,\quad W\le\min(A,A-q+w).
\]
This follows by separating \(q<A/2\) and \(q\ge A/2\).
Truncating after approximation makes the added area \(o(1)\)
by Chebyshev, without any assumption on the pore boundary.

The finite-square interpolation in (A3) absorbs the term
\(C\sqrt A\,\|U\|_2^2/d\) for the stated large absolute lower bound on \(b\).
Take this lower bound larger than \(D_1+3\). A cutoff vanishing in the
central square has support at most \(W\) in area. Applying (A3) to its
product with \(U\) bounds the outer squared norm by
\(CW(E+CAE)\le CWE\). In (A4) the differentiated-cutoff cost is therefore
\(O(b^{-2}WE)\). In the torsion bound its \(A^2\) factor is harmless
since \(A\le3\pi\). This leaves an effective area \(A-c'W\), giving
(A5) by the same scalar minimization as in LOCAL.

In §3 equality forces all energy into the centered signed axial disk by
the planar inequality and lower semicontinuity. All other entries vanish
by the area bound. Tangential convergence plus the vanishing outer
mass then improves the cutoff estimate to \(o(1)W\) in squared norm.
Hölder on outer area at most \(W\) gives a discarded absolute integral
\(o(1)W\). The second cutoff bounds the required flux power by
\(\nu(S_{D_1})+o(1)W\), contradicting (A5) in the stated sequence.
No additional normal-derivative hypothesis is needed.

## GLOBAL 2f2011800bb4

The minimum for a fixed feasible pore is attained. Fixed mean gives
coercivity and excludes constant differences in the uniqueness argument.
Signed permutations preserve the no-slip closure and transform minimizers
into minimizers, with the sign of the flux corrected by the column action.
On invariant subregions the factor \(\pi/24\) on all three gradient
energies gives exactly \(\pi/8\) on the first column. This also applies
on \(Q_{2r}\) after recentering.

For §2, before the random shifts the free intervals have length in
\([2R,3R]\), so moving both ends by at most \(R/4\) stays within
the side bounds of LOCAL. For each point only a bounded number of the
internal endpoints can put it in the belt. The endpoint law, conditional
on \(d\), gives probability \(O(\eta)\) in each case. The two fixed
radii use the common uniform \(d\), requiring no independence between
coordinates. Integrate over the original \(F_D\), which is independent
of the partition. On free values of \(x_i\), any capped contribution
of \(1/2\) has a distinct equal reflected contribution on the same
section. The transverse two-fixed-interval squares instead use cap one.
The integrated bound \(3(L-4d)\) follows, including for intervals close
to the fixed faces at the periodic seam.

Let \(\mathcal B\) be the union of the two-sided belts. The application
to a box with at least two free coordinates costs
\(.99\mu(B)+C\mu(\mathcal B\cap F_D\cap B^{+\eta R})\) because
all these enlarged boxes have two coordinate distances at least
\(d-\eta R>D\). For one-free-coordinate boxes the increment lies
transversely at distance at least \(d\) from a fixed center and in the
same belt. Their deficits sum to at least
\(\alpha\) times their original \(F_D\) mass, with \(D=D_1\).
Bounded overlap is uniform in \(R,\eta\). Thus the coefficient
\(C'\eta\) in the final inequality does not grow when choosing the large
\(R(\eta)\). Taking \(\eta\) first controls all three sums in (G4).

For §3, the two free coordinates defining \(F_D\) range over unions
of intervals of length \(L/2-2D\). Unfold the remaining full circle once.
The resulting finite cover has bounded aspect ratios, so the small
volume and gradient budget controls both \(L^2\) and \(L^1\) there.
The difference between each small square and the large cutoff at its
center lies in \(F_D\) for free \(x_i\), as does every transition strip.
Divergence bounds the large-cutoff variation by \(O(1/L)\) on the full
positive free interval. Approximating by its average therefore incurs
only \(O(1)\) integrated error. The selected good sections cannot have
unbounded fluxes, by (A5) once \(M-\min(1,|m|)\) is small.

A same-direction pair of expanded square cylinders is disjoint.
An intersection for different directions forces both longitudinal
coordinates to be free, hence lies in \(F_D\). This gives the stated
\(3L+O(1)\) bound even if two or more limiting signed fluxes cancel on
some section. In the limit the signed fluxes sum to one and the sum of
their absolute values is at most one. Since they lie in
\(\{0,1,-1\}\), just one is positive. Transverse permutation invariance
excludes the mixed pairs. The shift by \((h,h,h)\) commutes with every
signed permutation on the torus. It exchanges the free semicircles but
preserves their union and the aggregate estimates. For a vanishing
center \(|c_a|<1/16\) eventually. On the exceptional set
\(|m_a|>1/8\) its integrated mass is at most the length plus its deficit.
Elsewhere the mass is at most twice its deficit. This proves the
\(O(1)\) removal of all other centers without assuming a pointwise
rate for \(c_a\).

For §4, the set \(|t|>r\) is one connected arc, including the old
face identification. Flux differentiation in the transverse variable
uses only the gradient of the cutoff. It introduces no jump at the
identification. Thus the mean absolute value \(O(1/L)\) and variation
\(O(1/r)\) give the supremum bound. The additional integrability
follows by planar torsion after partitioning the transverse torus.
Every term is supported in \(F_D^0\). In particular a distant small
branch that carries persistent nonzero flux still contributes at most
\[
 \int |b_i|\le \|b_i\|_\infty^{1/3}\int |b_i|^{2/3}=O(r^{-1/3}).
\]
On the central square the loss from replacing \(|1-b_i|^{2/3}\) by
one is at most \(|b_i|\) once \(\|b_i\|_\infty<1\). The three charged
exterior cylinders have disjoint interiors, including across the seams.
Thus the lower bound \(3(L-2r)-o(1)\) uses the entire arc and has no
constant end loss. The identity (G2) gives (G7) with the stated sign.

For §5, the gauge of \(K\) is Lipschitz since \(K\) contains a fixed
ball about zero. If two coordinates of a surface point have moduli at
most \(D\), that point lies on a flat cap for large \(r\), inside the disk
of radius \(D_*-2\). This verifies the location of the discarded
surface and plane traces. Coarea controls all the integrals used to
choose \(r\), and \(\int_{L^{1/4}}^{L^{1/2}}dr/r=(\log L)/4\).
At the a.e. good radii the restrictions from plane and cap agree
in the overlap by ordinary Sobolev slicing. The first column on an
\(i\)-cap tends to \(P\) only for \(i=1\), and otherwise to zero.
On the annular cutoff the small support supplies uniform Poincaré.
Scaled square interpolation on the transverse torus gives squared norm
\(O(\lambda^2)\). Hölder then gives the required
\(O(\lambda^{3/2})\) error of each outward flux.

Finally (G3) gives a finite uniform upper bound on the nonnegative
savings. Each fixed junction produces the lower bound by the exact
volume restoration of #10683 §5, with a fixed transverse envelope.
Its periodic no-slip condition is local across the seams because the
outlet fields already agree on an open straight-pipe neighborhood.
The ordinary union gives strict positivity, so a subsequence realizing
the unrestricted limsup can use nonnegative savings. Applying GLUE
b511ef877fd1 to this subsequence gives (G1). No maximizer in either
shape class and no interchanged limits in the radius and cell size
are required.
