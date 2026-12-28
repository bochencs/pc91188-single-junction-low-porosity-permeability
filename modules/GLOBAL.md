# Unrestricted localization of the cubic Stokes saving

This argument uses the pore convention and the junction score of Zhang and Cui, #10683 §§2–5, together with LOCAL, AXIS and the continuation lemma in GLUE. It proves
\[
 \lim_{L\to\infty}S(L)=J
   =\lim_{C\to\infty}\liminf_{L\to\infty}S_C(L)<\infty . \tag{G1}
\]
The unrestricted step is the upper bound. We work along any sequence of admissible pores with \(L\to\infty\) and nonnegative saving. No diameter, regularity or connectivity assumption is added.

## 1. Flux and cost

For each direction \(i\), take the energy minimizer \(U^i\) with mean integral \(L e_i\). It exists by the direct method in the affine closed subspace of the zero-extended \(H^1_0\) space. Poincaré on the torus with prescribed mean gives compactness at each fixed \(L\), and strict convexity at fixed mean gives uniqueness. The pore symmetry gives equal energies \(R_{\rm flow}\) and, for each signed permutation \(P\),
\[
 U(Px)=P U(x)P^T .
\]
In particular all diagonal entries are separately even about both fixed points of each coordinate circle, 0 and \(h=L/2\). Full-plane fluxes in the positive coordinate conventions satisfy
\(\int_{x_i=t} U_i^\alpha=\delta_{i\alpha}\) almost everywhere.

Use \(\mu\) from LOCAL. On every signed-permutation invariant region, its mass is \(1/g\) times the energy of the first column plus \(2/(3\pi)\) times the pore volume, where \(g=8/\pi\). On the whole torus,
\[
 \mu(\mathbb T_L^3)=3L-G,\qquad G=L-R_{\rm flow}/g. \tag{G2}
\]
Write \(d_i\) for coordinate distance to \(\{0,h\}\) and \(F_D\) for the region where at least two \(d_i\)'s exceed \(D\). Set \(D=D_1\) from AXIS for §§2–3. We first prove
\[
                         \mu(F_D)=O(1),\qquad G=O(1). \tag{G3}
\]

## 2. Partition with reflected intervals

Fix a small \(\eta>0\), to be specified independently of all box sizes. Fix \(R\) large enough for (L1), with \(\eta R\ge b_0\) from (A1), \(R>10D\). Take \(L\) sufficiently large relative to \(R\). On each circle use the same partition. There are two fixed intervals of radius \(d\in[R,2R]\) around 0 and \(h\). Partition \((d,h-d)\) into free intervals of lengths between \(R\) and \(6R\), reflected on the negative semicircle.

We shall choose the partition so the part of \(F_D\) within distance \(2\eta R\) of any dividing plane has \(\mu\)-mass at most \(C\eta\mu(F_D)\), with an absolute constant \(C\). To see this, choose \(d\) uniformly in \([R,2R]\). For fixed \(d\), subdivide \((d,h-d)\) first into equal intervals of length between \(2R\) and \(3R\), then displace each internal endpoint uniformly within \(R/4\) of its position. Conditional on \(d\), any given point has probability at most \(C\eta\) to be near such an endpoint. The same bound holds unconditionally for the endpoints determined by \(d\). Reflection, a union bound and integration give the choice.

Use product boxes of the resulting partition. For direction \(i\) consider only transverse sections at free values of \(x_i\), of total length \(L-4d\). On such a section sum the absolute diagonal fluxes through its box sections, capped as follows.

* For a box with just one free coordinate use cap 1.
* For a box with two or three free coordinates use cap \(1/2\).

This sum is at least one. Indeed the first type individually contributes one if its cap is reached. In the second type, at least one transverse interval is free and has a disjoint reflected partner with identical flux. If any such cap is reached, its pair contributes one. When no cap is reached use the triangle inequality for unit flux. Thus the integrated sum over directions is at least \(3L-12d\).

For boxes with at least two free coordinates, apply (L1) to their contributions, dropping any nonparticipating terms on the left. Such boxes lie in \(F_D\), even after enlargement. Each contributes at most \(.99\mu(B)\) plus a constant times the mass in the boundary belt from (L1). For a box with one free coordinate apply (A1) on each section, with \(b=\eta R\). Enlarge **only transversely**, so any extra mass is in \(F_D\). Write \(\mathcal D\) for the sum of the integrals of \(M-\min(1,|m|)\) on these sections, with the notation of (A1). It controls \(\alpha\) times their original mass inside \(F_D\). Boxes with no free coordinates contribute nothing. Denote their total mass by \(\mathcal C\), and the mass of original boxes with at least two free coordinates by \(\mathcal E\).

All added costs are on the selected belt in \(F_D\), counted with bounded multiplicity by the side length bounds. Consequently
\[
 3L-12d\le 3L-G-\mathcal C-\mathcal D-.01\mathcal E+
 C'\eta\mu(F_D).
\]
The constant \(C'\) is absolute, and
\(\mathcal C+\mathcal D+.01\mathcal E\ge\min(\alpha,.01)\mu(F_D)\).
Choose \(\eta\) small enough to absorb the last term with half to spare, and then choose the fixed \(R\) as above. This proves (G3) and also
\[
             \mathcal C+\mathcal D+\mathcal E=O(1). \tag{G4}
\]

## 3. Choosing a common center

We will repeatedly use the following observation. Whenever the mass of \(F_D\) is bounded, so are
\(\int_{F_D}(|U|^2+|U|)\).
Indeed \(F_D\) is covered by a bounded number of boxes with sides comparable to \(L\), contained in \(F_D\), using two coordinates with \(d_i>D\) and the entire third circle. Use the scaled Sobolev and support argument of LOCAL §1 in these boxes. The same observation holds when coordinate distance is taken only from zero.

Fix a direction \(i\), and a pair \(a\) of transverse fixed points, each either 0 or \(h\). Write \(m_a(t)\) for the section integral of \(U_i^i\) on the square of radius \(d\) there. On the interval \(I=(d,h-d)\), replace the square indicator by a transverse smooth cutoff equal to one on the concentric square of radius \(L/16\) and supported within radius \(L/8\), with gradient \(O(1/L)\). The profile changes by \(O(1)\) in \(L^1(I)\), by (G3) and the preceding observation, because all differences are in \(F_D\). The new profile has total variation \(O(1/L)\) there by divergence, since the transverse gradient is also in \(F_D\). Therefore there are constants \(c_a\), depending on \(L\), with
\[
   \int_I|m_a(t)-c_a|\,dt=O(1),\qquad
   \sum_a c_a=1+O(1/L). \tag{G5}
\]
The sum follows from unit flux and the bounded \(L^1\) cost outside the four squares.

By (G4), for each \(a\) there is a section on which \(M-\min(1,|m_a|)\) and \(|m_a-c_a|\) both tend to zero. The equality classification in AXIS implies that every limit of \(c_a\) lies in \(\{0,1,-1\}\), and these numbers are bounded. We must also rule out cancellation of unit fluxes of opposite signs. The four expanded squares for each \(i\) are disjoint. Across directions their corresponding cylinders intersect only in \(F_D\) and there at bounded multiplicity. Thus their integrated section masses over both free semicircles and all directions sum to at most \(3L+O(1)\), by (G2)–(G3). Their capped absolute fluxes give a lower bound for this sum. By (G5), reflection in \(x_i\), and permutation symmetry, this implies
\[
                    \sum_a\min(1,|c_a|)\le1+O(1/L).
\]
Here the cutoffs for \(c_a\) may be taken permuted from the same symmetric transverse cutoff, and \(c_a\) the profile average. It follows that, along a subsequence, exactly one pair has limit 1 and all others limit zero. Exchanging the transverse coordinates excludes a mixed pair. Permutations force the same choice in all directions. Translation by \((h,h,h)\) if needed places the selected pair at \((0,0)\) without changing any problem condition.

The other cylinders cost only \(O(1)\) in total. For each such pair, the set of free sections where \(|m_a|>1/8\) has bounded length by (G5). On it \(M\le 1+(M-\min(1,|m_a|))\). On its complement the last bound in (A1)'s statement gives \(\min(1,|m_a|)\le M/2\). Use (G4) and reflection. We conclude
\[
 \mu(F^0_D)+\int_{F^0_D}(|U|+|U|^2)=O(1),
 \quad F^0_D=\{\text{at least two }|x_i|>D\}. \tag{G6}
\]
Indeed the corners and boxes with two free coordinates have bounded cost, as do the unselected cylinders. In a selected cylinder only transverse points outside \(S_D\) need to be included, covered by (A1). Use coordinate representatives in \([-h,h]\) for absolute values.

## 4. Discarding the exterior without a constant loss

For any \(r\to\infty\), \(r<L/4\), choose smooth transverse cutoffs \(\chi\) equal to one on \(S_{r/2}\), zero outside \(S_r\), of modulus at most one and with gradient \(O(1/r)\). For each direction \(i\) and \(|t|>r\), put
\[
 b_i(t)=\int_{x_i=t}(1-\chi)U_i^i.
\]
On the single arc \(|t|>r\) of the coordinate circle, (G6) and divergence imply
\[
 \int |b_i|=O(1),\qquad {\rm Var}(b_i)=O(1/r),\qquad
 \|b_i\|_\infty=O(1/r).
\]
In fact the derivative only uses the transverse gradient of \(\chi\), and the arc has length at least \(L/2\). Also
\(\int |b_i|^{2/3}=O(1)\).
To see this split \(1-\chi\) by a fixed finite smooth partition of unity on the scaled transverse torus into Euclidean charts, with gradients \(O(1/L)\). Use subadditivity, planar torsion as in (L2) on each chart and (G6) for all cost and cutoff terms. Consequently
\[
                    \int |b_i|=O(r^{-1/3})=o(1).
\]
The central section flux using \(\chi\) equals \(1-b_i\). Its \(2/3\) power in absolute value thus integrates to at least \(L-2r-o(1)\). Apply the sharp planar inequality to \(\chi U_i^i\). Its cutoff energy error is \(O(1/r)\) in total because both the transverse gradient and the function have bounded squared integral on the transition by (G6). The three cylinders \(\{|x_i|>r,\ x_\perp\in S_r\}\) are disjoint. Summing gives
\[
 \mu(\mathbb T_L^3\setminus Q_{2r})\ge 3(L-2r)-o(1),\qquad
 H_{2r}=6r-\mu(Q_{2r})\ge G-o(1). \tag{G7}
\]
In particular the central cost is \(O(r)\). This step permits arbitrary defects at distances growing with the period.

## 5. Good traces

Choose a fixed radius \(D_*>2\) large enough that the disk of radius \(D_*-2\) contains the transverse square \(S_D\). Increase the fixed \(R\) from §2 at the outset if needed so each selected square contains the disk of radius \(D_*+2\). Let \(K\) be the smooth convex body of GLUE §1 with six planar caps. For \(L^{1/4}<r<L^{1/2}\), record the following quantities, all nonnegative.

1. On the six full coordinate planes \(x_i=\pm r\), record the area of the pore and integral of \(|\nabla U|^2\) outside the disks of radius \(D_*-2\).
2. Record the same quantities on \(\partial(rK)\) outside the six disks of radius \(D_*\).
3. For the selected axis squares on those planes, record \(M-\min(1,|m|)\) and \(|m-c_{(0,0)}|\) from §§2–3.

Let \(\lambda(r)\) be the sum. It has integral \(O(1)\) on this range. For the first two items use (G6) and coarea, since the gauge of the convex body is Lipschitz and away from the disks every point on the surface is in \(F^0_D\) for large \(r\). Indeed near each axis the boundary is exactly a planar cap, and the rest scales away from the axes. For the third item use (G4)–(G5). By averaging with \(dr/r\) choose radii such that
\[
                            r\lambda(r)=O(1/\log L)=o(1).
\]
Take good slices throughout. Sobolev slicing in scaled surface charts gives \(H^1\) traces with the corresponding tangential derivatives, and zero almost everywhere off the pore there. This follows also by approximation in \(H^1\) and coarea on the fixed annular range for each \(L\).

By (A1)'s equality classification and \(c_{(0,0)}\to1\), on the six disks of radius \(D_*+2\) the first column converges in \(H^1\) to the fields required by GLUE, with the same Cartesian convention at both ends. The full planes have the exact positive-coordinate fluxes of §1. The flux omitted by restricting to any radius-\(D_*\) disk is \(O(\lambda(r)^{3/2})\). Indeed cut off to zero inside radius \(D_*-2\), equal to one outside \(D_*\), and estimate the absolute integral of the resulting field. In the transition annulus the \(L^2\) norm is bounded by a constant times the tangential gradient norm by Poincaré, since a fraction tending to one is zero there. Thus the resulting field has support area at most \(\lambda(r)\) and gradient energy \(O(\lambda(r))\). Its squared norm is \(O(\lambda(r)^2)\) by the scaled interpolation proof of (A3) on the transverse torus. Hölder proves the assertion.

Apply GLUE §1 to \(u=U^1\) with \(D_*\) and these radii. Together with (G7) it yields
\[
                              J\ge H_{2r}-o(1)\ge G-o(1).
\]
The argument applies along a subsequence of any sequence of nonnegative savings. By (G3) the unrestricted limsup is finite. The periodic restoration and bounded-junction lower bound in #10683 §§4–5 give \(J\le\lim_{C\to\infty}\liminf_{L\to\infty}S_C(L)\), and \(J>0\) already for the ordinary union of three unit tubes carrying \(P\). Indeed its volume deficit is strictly positive and its energy saving is zero. The reverse comparisons now follow by taking near maximizers along a limsup sequence. This proves (G1).
