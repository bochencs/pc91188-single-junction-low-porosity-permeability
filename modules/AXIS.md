# Sections at fixed axes

Use the notation of LOCAL. Write \(S_d=(-d,d)^2\). On a plane with coordinate normal \(e_i\), set \(f=U_i^i\) and
\[
 d\nu=(\pi|\nabla U|^2/24+2\,1_\Omega/(3\pi))\,dA.
\]
Here the gradient includes both tangential derivatives and any recorded normal derivative. Only \(H^1\) regularity on the section and the vanishing off \(\Omega\) are needed. Suppose \(f\) is even separately in the two transverse variables.

**Section estimate.** There are absolute constants \(D_1>2,\alpha>0,b_0>0\) such that for \(d\ge b\ge b_0\),
\[
 h=\min(1,|m|),\quad m=\int_{S_d} f,\qquad
 h\le M-\alpha \nu(S_{d+b}\setminus S_{D_1}),\qquad M=\nu(S_{d+b}). \tag{A1}
\]
We also have \(h\le |m|^{1/3}M\). If \(M-h\to0\), along subsequences either \(M,m\to0\) or \(M\to1\) and \(m\to\pm1\). In the latter case the fields converge in tangential \(H^1\) on the squares to the matrix whose only nonzero entry is
\(\pm(2/\pi)(1-|y|^2)_+\) in position \(ii\). All recorded normal derivative energies then tend to zero. The choices \(d,b\) need not diverge.

## 1. A planar area loss

For a nonnegative compactly supported \(H^1\) function \(v\) with the two reflection symmetries, suppose its nonzero set lies up to null sets in a region of area \(A\le3\pi\). Put \(W\) equal to the area of that region outside \(S_{D_0}\), where \(D_0=100\). Then
\[
 (\int v)^2\le \frac{\int|\nabla v|^2}{8\pi}
             (A^2-cAW) . \tag{A2}
\]
Here and below \(c>0\) denotes an absolute constant, allowed to decrease.

First consider smooth symmetric functions, allowing an initial positive truncation and area up to \(4\pi\). At a regular positive level \(t\) let \(q(t)\) be the area and \(P(t)\) the perimeter of the superlevel set. Write \(q_0\) for the area of the positive set. Let \(t_*\) be the infimum of regular levels with perimeter at most 80, including empty levels. For \(0<t<t_*\), almost everywhere,
\(q(t)^2/P(t)^2\le q(t)/(8\pi)\).
The level-set Cauchy–Schwarz argument of Zhang and Cui #10683 §17 now gives
\[
 (\int \min(v,t_*))^2
 \le \frac{\int|\nabla\min(v,t_*)|^2}{8\pi}
             \tfrac12 (q_0^2-q(t_*)^2).
\]
Indeed the energy density on a regular level times \(-q'\) dominates \(P^2\). After Cauchy–Schwarz the remaining integral of \(q(-q')\) is at most the half difference of squares, allowing singular variation.

Take regular \(t\downarrow t_*\) with \(P(t)\le80\), allowing the constant sequence if the infimum is attained. Each connected component of the positive set of \((v-t)_+\) has both coordinate widths at most 40, by projection of its boundary. Each component reaching outside \(S_{D_0}\) therefore has a disjoint reflected copy of equal area, so its own area is at most \(q(t)/2\). Applying the usual planar torsion bound separately to these components and Cauchy–Schwarz gives a coefficient in place of \(A^2\) equal to at most
\[
 \sum_j A_j^2\le q(t)^2-\tfrac12 q(t)W_t ,
\]
where \(A_j\) are component areas and \(W_t\) is the superlevel area outside \(S_{D_0}\). Pass to \(t_*\) and combine the two pieces by Cauchy–Schwarz using their disjoint gradient energies. With \(q=q(t_*),w=W_{t_*}\), the total coefficient is at most
\[
 \tfrac12(A^2-q^2)+q^2-\tfrac12 q w
 \le A^2-cAW.
\]
For the last step use \(W\le A-q+w\), separating \(q<A/2\) and \(q\ge A/2\).

For general \(v\), approximate symmetrically by smooth compactly supported functions with \(H^1\) errors \(o(\varepsilon)\), and take their positive parts above \(\varepsilon\). Their positive sets outside the prescribed region have area \(o(1)\) by Chebyshev. Enlarge the region by that excess and pass to the limit using convergence of positive truncations in \(H^1\) and in \(L^1\) on a common compact support. This proves (A2).

## 2. Cutting off a square

If \(M\ge2\) then \(h\le M/2\) and \(h\le |m|^{1/3}M\) directly. Otherwise \(A=|\Omega\cap S_{d+b}|\le3\pi\). Write \(E=\int_{S_{d+b}}|\nabla U|^2\). Throughout these squares,
\[
 \|U\|_2^2\le C A E . \tag{A3}
\]
For example, the scaled planar interpolation bound
\(\|U\|_4^2\le C\|U\|_2(\|\nabla U\|_2+d^{-1}\|U\|_2)\)
and Hölder give this by absorption. It also applies with \(A\) replaced by the area of any smaller support.

Let \(\chi\) be an even smooth cutoff between zero and one, equal to one on \(S_d\), compactly supported in \(S_{d+b}\), with derivatives up to order two bounded by \(C b^{-j}\) in order \(j\). Use \(v=\chi |f|\). We have
\[
 \int|\nabla v|^2=\int\chi^2|\nabla_{\rm tan} f|^2-\int\chi\Delta\chi\, f^2
 \le E+C b^{-2} W E . \tag{A4}
\]
Indeed (A3) on a cutoff vanishing in \(S_{D_0}\) and equal to one outside \(S_{D_0+1}\) bounds the \(L^2\) mass there by \(CWE\). Take \(b_0>D_0+9\) sufficiently large so that (A2), (A4) imply
\[
 |m|^2\le(\int v)^2\le \frac{E}{8\pi}(A^2-cAW).
\]
In particular the weighted arithmetic-geometric mean inequality with effective area \(A-c'W\) gives
\[
 |m|^{2/3}\le M-c''W . \tag{A5}
\]
Since \(h\le |m|^{2/3}\), this controls the distant area. Also \(h\le |m|^{1/3}M\).

## 3. Energy and equality

For clarity we first prove compactness in the equality case of (A5) and \(h\le M\). Along any sequence with \(M-h\to0\), (A5) implies \(W\to0\). Passing to limits of the numbers \(m,M\), the function \(|m|^{2/3}-\min(1,|m|)\) can vanish only at \(0,\pm1\). In the nonzero case, equality in the arithmetic-geometric mean forces \(A\to\pi\), \(E\to8/\pi\).

Use local Rellich compactness on \(S_{D_0+3}\) and take a subsequence. By (A3), the \(L^2\) mass outside \(S_{D_0+1}\) tends to zero. The limit extends by zero, and has scalar integral \(\pm1\) by the uniform bound on area. Its nonzero set has area at most \(\pi\) by almost everywhere convergence. The planar torsion inequality forces full energy \(8/\pi\), strong convergence of all gradients and vanishing of any remaining gradient energy. Equality gives a signed unit-flux disk profile. One can see this directly from the same level argument as in §1 with \(P^2\ge4\pi q\). Equality requires equality in the planar isoperimetric inequality at almost every positive nonempty level of the absolute value. Here coarea gives the reciprocal-gradient bound for almost every level as in #10683 §17. Equality also precludes a positive-measure set of nonempty levels where \(-q'=0\), by the level Cauchy–Schwarz bound. The superlevel disks are centered by reflection symmetry, and equality in the unit disk torsion bound gives the formula. Equality of the absolute and signed integral in modulus fixes its sign. All other entries have zero gradient and vanish by support. This is the stated strong convergence. For \(M\to0\) the strong vanishing follows directly from (A3).

Now put \(D_1=D_0+6\). If (A1) failed for any positive uniform \(\alpha\), there would be a sequence with
\[
 0\le M-h=o(\nu(S_{d+b}\setminus S_{D_1})),\qquad
 \nu(S_{d+b}\setminus S_{D_1})>0.
\]
The cases \(M\ge2\) and \(M\to0\) are excluded by the bounds already proved. In the remaining case the energy and \(L^2\) mass beyond \(S_{D_0+1}\) tend to zero. Applying (A3) to a cutoff vanishing there on the inside and equal to one outside \(S_{D_0+2}\) gives
\(\|U\|^2_{L^2(S_{d+b}\setminus S_{D_0+2})}=o(1)W\).
Use a fixed cutoff \(\psi\) equal to one on \(S_{D_0+3}\), supported in \(S_{D_1}\), and \(0\le\psi\le1\). Hence \(|m|\le\int\psi |f|+o(1)W\) by Hölder and the area bound \(W\) on the discarded set. The identity in (A4) now bounds the cutoff energy by the energy inside \(S_{D_1}\) plus \(o(1)W\). Since \(|m|\to1\), the ordinary planar inequality gives
\[
 h\le |m|^{2/3}\le \nu(S_{D_1})+o(1)W.
\]
Together with \(c'' W\le M-h\) from (A5) this contradicts the sequence. Thus (A1) holds with absolute constants.
