# A strict local estimate away from the fixed axes

Throughout, velocity columns \(U^\alpha\) of a real \(3\times3\) matrix \(U\) are solenoidal and locally \(H^1\). They vanish almost everywhere off a measurable pore \(\Omega\). Use the measure
\[
 d\mu=(\pi|\nabla U|^2/24+2\,1_\Omega/(3\pi))\,dx.
\]
Norms of matrices are Euclidean. For a rectangular box \(B\), \(B^{+h}\) moves all faces out by \(h\), and \(B^{-h}\) moves them in.

**Local estimate.** There is an absolute \(C\). Fix \(0<\eta<1/20\). Whenever the side lengths of \(B\) lie in \([R,6R]\), the fields are defined on \(B^{+\eta R}\), and \(R\) is sufficiently large depending on \(\eta\), we have
\[
 \sum_{i=1}^3\int_{\mathbb R}
  \min\left\{\tfrac12,\left|\int_{B\cap\{x_i=t\}} U_i^i\,dA\right|\right\}\,dt
 \le .99\,\mu(B^{+\eta R})+
 C\mu(B^{+\eta R}\setminus B^{-\eta R}). \tag{L1}
\]
The cap \(1/2\) accounts for the reflected copies of any opening away from a fixed axis. No regularity of the pore or bound on its number of components is used.

## 1. Scaling and planar inequality

Write \(M=\mu(B^{+\eta R})\). The claim is immediate if \(M=0\) or \(M>20R\). Center the box at zero and write \(z=x/R\), \(D=B/R\), \(m_R=M/R\). In these coordinates let \(\mu_R\) be the image of \(\mu/R\) and \(T_R\) the image of \(U\,dx/R\). Its rows project along the corresponding coordinates with densities given by the original section fluxes. The columns remain divergence free.

On the enlarged box, with constants uniform in all side lengths,
\[
 \int |U|^2\le C M^{2/3}\int|\nabla U|^2 .
\]
Indeed apply Hölder on the support, then the scaled Sobolev inequality on a box, absorbing \(CM^{2/3}R^{-2}\int|U|^2\).

For a Lipschitz function \(\chi(z)\) of modulus at most one, compactly supported in \(D^{+\eta}\), define the profile for a unit vector \(n\) by
\[
 f_{n,\chi,R}(s)=\int_{n\cdot x=Rs}\chi(x/R)U(x)^T n\,dA .
\]
The sharp planar torsion inequality for a compactly supported scalar field \(v\) on support of area at most \(a\) is
\((\int |v|)^2\le a^2\int|\nabla v|^2/(8\pi)\).
It follows by symmetric rearrangement and the disk torsion function. Apply it to \(|\chi U|\) on planes, then minimize over the plane energy and area. This gives
\[
 \int |f_{n,\chi,R}|^{2/3}ds
 \le \mu_R(\operatorname{supp}\chi)+o(1)m_R. \tag{L2}
\]
The same estimate holds for the scalar profiles with integrand \(|\chi U|\). In fact the pointwise bound is \(\pi e/24+2a/(3\pi)\), using the section energy \(e\) of the cutoff matrix and the pore area \(a\) in its cutoff support. The integrated cutoff error is \(o(1)m_R\) by the box inequality and Cauchy–Schwarz, uniformly for any fixed Lipschitz bound. Here and below the little-oh limits first send \(R\) to infinity.

## 2. A change of coordinates

It suffices to consider sequences with \(R\to\infty\). Pass to a limit box \(D_0\) and \(m_R\to m_*\). We need a bound on local current mass. Direct use of \(T_R\) need not supply one.

Use an auxiliary cutoff equal to one on \(D_0^{+.8\eta}\), supported inside \(D_0^{+.9\eta}\). Denote by \(g_i(s)\) the section cost with this cutoff on \(x_i=Rs\), using the full gradient of the cutoff matrix and the entire enlarged pore area on the section. Thus
\[
 \int g_i\le 2m_R,\qquad
 \int_{x_i=Rs,\ x/R\in D_0^{+.8\eta}}|U|\,dA\le g_i(s)^{3/2}.
\]
Fix \(\Lambda=10^6/\eta\). Define
\[
 F_{i,R}(t)=\int_0^t 1_{\{g_i(s)\le\Lambda\}}ds,\qquad
 F_R(z)=(F_{i,R}(z_i))_{i=1}^3 .
\]
Set \(g_i=0\) outside the defining interval. Each coordinate map is nondecreasing, 1-Lipschitz and within \(2m_R/\Lambda\) of the identity. Take a subsequence converging uniformly on compact sets to a coordinate map \(F\). The pushforwards
\[
 T'_R=(F_R)_\#(DF_R T_R),\quad
 V_R=(F_R)_\#|DF_R T_R|,\quad
 \bar\mu_R=(F_R)_\#\mu_R
\]
are considered on \(O=D_0^{+.6\eta}\), whose preimage is inside \(D_0^{+.8\eta}\). We have \(V_R(O)\le 6\sqrt\Lambda\,m_R\). Moreover the variation of row \(i\) of \(T'_R\) projects onto coordinate \(i\) with density bounded by \(\Lambda^{3/2}\), by one-dimensional substitution. The chain rule shows that \(T'_R\) has divergence-free columns in \(O\). Pass to locally weak limits \(T,V,\bar\mu\) of these three measures, respectively. In particular \(|T|\le V\).

For any fixed smooth test \(\phi\) of modulus at most one supported compactly in \(O\), use \(\chi=\phi\circ F_R\). The distributional derivative of \(f_{n,\chi,R}\) is
\[
 (n\cdot z)_\#\left[(DF_R T_R)^T\nabla\phi(F_R(z))\right]. \tag{L3}
\]
This follows from divergence by testing with \(\chi(z)\psi(n\cdot z)\). The analogous projected row of \(\phi T'_R\) on coordinate \(i\) has density \(h_{i,\phi,R}\). It has bounded variation by the same identity with \(F_{i,R}(z_i)\) in the projection. By substitution, for almost all \(s\) such that \(F'_{i,R}(s)=1\),
\[
 h_{i,\phi,R}(F_{i,R}(s))=f_{e_i,\chi,R}(s).
\]
Indeed a monotone map has only countably many nonsingleton fibers, with preimages negligible for \(F'_{i,R}(s)ds\). The compressed profiles converge strongly in \(L^1\) by BV compactness and uniqueness of their weak limit, the projected row \(h_{i,\phi}\) of \(\phi T\). Thus (L2) and the closed support bound give
\[
 \int |h_{i,\phi}|^{2/3}\le\bar\mu(\operatorname{supp}\phi). \tag{L4}
\]

Choose one such \(\phi\) equal to one on \(D_0^{-.3\eta}\), zero outside \(D_0^{+.3\eta}\). In (L1) divided by \(R\), replacing \(1_D\) by \(\chi\) costs at most
\(3\mu_R(D^{+\eta}\setminus D^{-\eta})+o(1)m_R\).
Indeed the difference is supported in a belt of thickness \(.4\eta\) on either side. Use a larger smooth belt cutoff there, (L2) for its scalar profile and \(\min(1/2,u)\le u^{2/3}\) for \(u\ge0\).

If \(m_*=0\), (L3) gives \(\sup|f_{n,\chi,R}|=O_{\eta,\Lambda}(m_R)\), since the profiles have compact support. Thus (L2) gives \(\int |f_{n,\chi,R}|=o(m_R)\), as needed. If \(m_*>0\), the discarded coordinate lengths and strong convergence give the following upper bound for the limsup of the cutoff expression,
\[
 \sum_i\int \min(1/2,|(h_{i,\phi})_i|)\,ds+3m_*/\Lambda . \tag{L5}
\]
The next two steps identify a sharp lower bound for the cost of this limiting current.

## 3. Rectifiability directly from slices

Disintegrate row \(i\) of \(T\) over Lebesgue measure \(dt\) in \(y_i=t\), with transverse vector measures \(\sigma_t\). This is possible by the variation projection bound. Work on compact subrectangles inside \(O\) with boundaries null for \(\bar\mu+|T|\). Choose nested finite partitions in the two transverse directions into rectangles with mesh tending to zero, with the same null property for all dividing planes. Approximate indicators of the corresponding prisms by smooth tests in (L4), taking successively smaller closed neighborhoods as supports. This gives, on the longitudinal subinterval \(I\),
\[
 \int_I\sum_{C}|\sigma_t(C)|^{2/3}dt\le\bar\mu(O)
\]
for each partition. The sums are increasing, hence bounded for almost every \(t\). For such a \(t\), the sums of \(|\sigma_t(C)|\) approach total variation on the rectangle by continuous approximation. Cells with \(|\sigma_t(C)|\le\varepsilon\) contribute at most \(C_t\varepsilon^{1/3}\) to those sums. All larger cells eventually lie in any given neighborhood of the finitely many atoms of variation at least \(\varepsilon\). Otherwise a converging sequence of points in those cells yields another such atom by shrinking diameters. Tightening the neighborhood and then sending \(\varepsilon\) to zero proves pure atomicity. Use countably many subrectangles exhausting \(O\).

We give the graph argument since no rectifiability assumption was imposed. In a fixed longitudinal and transverse box as above, for each smooth transverse test \(\psi\) compactly supported in the transverse interior, the distributional derivative of \(t\mapsto\sigma_t(\psi)\) is bounded in variation by \(\operatorname{Lip}(\psi)\) times the projection of \(|T|\) there. This follows by divergence. For almost every \(t\) the one-dimensional centered maximal density of this finite projection is finite. At pairs of good times, using Lebesgue representatives, we obtain
\[
 |\sigma_t(\psi)-\sigma_{t'}(\psi)|\le C_t|t-t'|\operatorname{Lip}(\psi).
\]
A countable dense test family and uniform Lipschitz approximation extend this to all compactly supported Lipschitz tests simultaneously. Group times by a common integer upper bound on \(C_t\).

For each atom of norm at least \(\delta>0\), choose \(r>0\) so small that within distance \(4r\) the remaining variation is at most \(\delta/4\), and this neighborhood is inside the transverse interior. Use countably many choices of \(\delta,r\) and rational balls of radius \(r/2\) containing the atom. In a fixed group, two selected atoms at transverse distance \(d>0\) can be compared using the tent of height and radius \(d\) centered at the first. The preceding inequality then bounds \(\delta d/2\) by \(C_t|t-t'|\). This also gives uniqueness at each time in that group. The selected atoms thus lie on a Lipschitz graph over a subset of times, extendible to an interval. Taking the union over the three rows shows that \(T\) is carried by a countably rectifiable set \(\Gamma\) and absolutely continuous for \(\mathcal H^1\) there, since null length implies null projections.

At \(|T|\)-almost every \(y\), the tangent measures under rescaling by \(l^{-1}\), with mass divided by \(l\) as \(l\downarrow0\), are a constant matrix times length on the tangent line for \(T\), and nonnegative finite multiples of the same length for \(\bar\mu,V\). Here one may partition \(\Gamma\) into disjoint finite-length graph pieces. On each piece use differentiation with respect to its length measure, the tangent formula for a Lipschitz graph, and zero density of singular parts, including mass on the other pieces. Divergence of the constant line matrix vanishes, so each column is parallel to the unit tangent \(\tau\). Write
\[
 T=\tau\otimes m\,\mathcal H^1|_\Gamma,\qquad
 w=\frac{d\bar\mu}{d\mathcal H^1|_\Gamma}
\]
on the pieces, ignoring any singular part of the cost and omitting zero-current points from \(\Gamma\).

## 4. Recovering the Euclidean section bound

We claim
\[
 w(y)\ge |m(y)|^{2/3}\qquad\text{for }|T|\text{-almost every }y. \tag{L6}
\]
Fix a typical \(y\) as above. For each coordinate with \(\tau_i\ne0\), the inverse \(G_i\) of the limiting coordinate function \(F_i\) is single-valued at \(y_i\) and has finite derivative \(G_i'(y_i)\ge1\). Indeed the ambiguous values are countable, derivatives of a monotone generalized inverse exist almost everywhere, and the area formula on the graph pieces discards the exceptional projected sets where \(\tau_i\ne0\). Choose either monotone inverse convention. At a point of differentiability both endpoints of neighboring fibers have the same first-order expansion, by one-sided limits. Put
\[
 n=\tau,\quad s_0=\sum_{\tau_i\ne0}\tau_iG_i(y_i),\qquad
 \gamma=\sum_{\tau_i\ne0}\tau_i^2 G_i'(y_i)\ge1 .
\]

For a smooth \(\varphi\) of modulus at most one supported compactly inside the unit ball, let \(\phi_l(z)=\varphi((z-y)/l)\) and use the **original** tilted planes in (L3). Consider the profile
\[
 u\mapsto f_{n,\phi_l\circ F_R,R}(s_0+lu).
\]
For \(F_R(z)\) within \(l\) of \(y\) in the defining boxes,
\[
 (n\cdot z-s_0)/l
 =\sum_{\tau_i\ne0}\tau_i G_i'(y_i)(F_{i,R}(z_i)-y_i)/l+o(1)
\]
uniformly in the successive limits \(R\to\infty\), \(l\downarrow0\). Here successive limits mean that the limsup of the error as \(R\to\infty\) tends to zero as \(l\downarrow0\). This follows by the inverse expansion applied to \(F(z)\) and uniform convergence of \(F_R\) for each fixed \(l\). Coordinates with zero tangent component never require an inverse.

The rescaled profiles have uniformly bounded support and variation in these successive limits. Indeed the variation is bounded by \(C V_R(\overline B_l(y))/l\), which remains bounded by the tangent formula after the first limit. This bound also permits replacing the projected argument of any smooth derivative test by the displayed linear expression **before** pushing forward, even if different currents cancel under \(F_R\). Thus by (L3) and the tangent of \(T\), the profile derivatives converge distributionally to the image under \(t\mapsto\gamma t\) of
\(m\,\partial_\tau\varphi(t\tau)\,dt\).
Consequently the compactly supported profiles converge in \(L^1\) to \(m\varphi((u/\gamma)\tau)\) by BV compactness. Equivalently one may take any sequence \(l\downarrow0\) and then choose \(R\) sufficiently large at each step for the fixed-\(l\) estimates and a countable dense set of tests.

Applying (L2), divided by \(l\), bounds the limiting integral of the \(2/3\) power by the limit of \(\bar\mu(\overline B_l(y))/l=2w(y)+o(1)\). Thus
\[
 \gamma |m|^{2/3}\int|\varphi(t\tau)|^{2/3}\,dt\le 2w(y).
\]
Taking bumps tending to one inside the ball proves (L6).

## 5. Strict saving

By the one-dimensional area formula on the graphs, the projected row \(h_{i,\phi}\) is almost everywhere the sum over the fiber of \(\operatorname{sgn}(\tau_i)\phi m\) for \(\tau_i\ne0\). The capped absolute value is subadditive. Hence the sum of integrals in (L5) is at most
\[
 \int_\Gamma\sum_i|\tau_i|\min(1/2,|m_i|)\,d\mathcal H^1
 \le\int_\Gamma \min(\sqrt3/2,|m|)\,d\mathcal H^1
 \le (\sqrt3/2)^{1/3}\bar\mu(O).
\]
Use Cauchy–Schwarz and (L6) in the last steps. Since \(\bar\mu(O)\le m_*\) and \((\sqrt3/2)^{1/3}+3/\Lambda<.99\), both cases of §2 prove (L1) by contradiction, for instance with \(C=4\).
