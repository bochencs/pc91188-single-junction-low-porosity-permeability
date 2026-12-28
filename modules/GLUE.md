# Compact solenoidal continuation of sparse traces for PC-091188

Use the definitions of Zhang and Cui, #10683, §§2–5. In particular
\(Q_{2r}=(-r,r)^3\), \(g=8/\pi\), and
\(H_{2r}=6r-E/g-2|\Omega\cap Q_{2r}|/(3\pi)\) for the given velocity.
All trace norms below are for the zero-extended field.

## 1. The interface

Let \(K\subset(-1,1)^3\) be a fixed smooth convex open body, invariant
under signed permutations and containing zero. Suppose its boundary has
six planar caps on \(x_i=\pm1\), each containing the centered disk of
radius \(1/4\). For example take
\(\sum_i F(|x_i|)<1\), with \(F\) smooth convex, zero on \([0,1/2]\),
strictly increasing above \(1/2\), and \(F(1)=1\).
Write \(\Sigma_r=\partial(rK)\). Let \(r\to\infty\), \(2r<L\), and take
any competitors from §2 of #10683 satisfying the following conditions for
a fixed \(D>2\).

* On the six planar disks of radius \(D+2\) the traces converge in
  \(H^1\) to the prescribed outlet fields \(P_*\). The two \(x\) outlets
  use \(P\) in the global coordinates and the other four use zero.
* The whole trace belongs to \(H^1(\Sigma_r)\). Off the six disks of
  radius \(D\), its nonzero area plus the integral of the squared
  tangential gradient is at most \(\lambda=o(1/r)\).
* On each radius \(D\) disk the outward flux differs from that of \(P_*\)
  by at most \(C\lambda^{3/2}\).

Then there are junctions in the exact sense of #10683 §4 with scores
\[
                       J(D_r,w_r)\ \ge\ H_{2r}-o(1).                 \tag{1}
\]
In particular this does not require the small traces away from the caps
to have zero flux on their individual connected components. One can
increase \(\lambda\) to include a budget measured on other surfaces.

For the last hypothesis it suffices that on each full transverse torus
\(x_i=\pm r\), the area and tangential energy of the trace outside the
central disk of radius \(D\) sum to at most \(\lambda\), with the usual
total flux there. To see this, cut off from zero to one in the annulus
\(D<|x_\perp|<D+1\) and apply the planar bound of #10683 §6 in coordinate
patches. Here and below the annulus itself has an \(L^2\) norm bounded by
\(C\sqrt\lambda\), by Poincaré with a zero set of at least half its area.
To get the \(L^1\) bound on the annulus up to the inner rim, extend its
restriction by reflection through the two circular boundaries inside a
fixed smaller collar, then multiply by a fixed cutoff. This preserves
the \(O(\lambda)\) bounds on area and squared gradient. The scaled torus
has a fixed finite cover with cutoffs of gradient \(O(1/L)\). For the
field cut off outside the disk the \(L^2\) term of these cutoffs is
controlled by the torus Poincaré inequality with a half-area zero set,
with constant \(CL\). In each patch the planar bound for the modulus
now gives an \(L^1\) cost \(O(\lambda^{3/2})\). The same annular argument
applies on the flat caps.

## 2. A fixed-size lift

In coordinates \((y,z)\in\mathbb R^2\times[0,1]\), let
\(h=(b,f)\in H^1(\mathbb R^2)^3\) be supported in the unit square
centered at zero, or in a fixed enlargement of it, with \(\int f=0\).
There is a solenoidal lift with this bottom trace, zero near the top,
supported transversely in another fixed square and with \(H^1\) norm
at most \(C\|h\|_{H^1}\).

Indeed take a fixed smooth compactly supported one-dimensional function
\(\varrho\) of integral one. Put \(m(t)=\int f(s,t)\,ds\) and
\[
 Y_1(s,t)=\int_{-\infty}^s(f(a,t)-\varrho(a)m(t))\,da,\qquad
 Y_2(s,t)=\varrho(s)\int_{-\infty}^t m(a)\,da .
\]
Then \(Y\) is compactly supported, \(\operatorname{div}_y Y=f\) and
\(\|Y\|_{H^1}\le C\|f\|_{H^1}\). For a compactly supported smooth
mollifier \(\beta\) on the plane and \(\chi\) equal to one near zero and
zero near one, set
\[
 A(y,z)=\chi(z)\left(Y(y)-\int_0^z\beta_t*b(y)\,dt\right),\qquad
 V=(-\partial_z A,\operatorname{div}_y A),\quad
 \beta_t(y)=t^{-2}\beta(y/t).
\]
The trace and divergence follow directly. Differentiating
\(\int\beta(a)b(y-za)\,da\) costs at most \(C\|\nabla b\|_2\) in
\(L^2_y\). The only extra estimate for the normal velocity follows by
Plancherel from
\[
 |\xi|^2\int_0^z |\widehat\beta(t\xi)|\,dt\le C|\xi|.
\]
Thus the lift works also for \(H^1\) data by approximation.

On a fixed physical square one can compress this lift to thickness
\(\varepsilon\le1\) while preserving the bottom trace. First lift
\((\varepsilon b,f)\), then read the lift at \(z/\varepsilon\) and divide
its two tangential components by \(\varepsilon\).
The energy is at most \(C\varepsilon^{-3}\|h\|_{H^1}^2\), with volume
\(O(\varepsilon)\). This will be used only for small data on the six caps.

## 3. Routing in a flat chart

Let \(H\ge1\). Let \(h\in H^1(\mathbb R^2)^3\) be supported in the
central half of a square of side \(H\), with
\[
             |\{h\ne0\}|+\int |\nabla h|^2\le \Lambda,\qquad
             0<\Lambda=o(1).
\]
Write \(\psi_a(y)=a^{-2}\psi(y/a)\) for a fixed smooth radial bump of
integral one supported in the unit disk. We build a solenoidal field on
\(0<z<H\) going from \(h\) to \(m\psi_{\sqrt\Lambda}e_z\) centered on
the square at the top, \(m=\int h_z\). The field stays within the square
for sufficiently small \(\Lambda\). It has closed support of volume at
most \(CH\Lambda\), energy at most \(CH\Lambda\), and squared \(L^2\)
norm at most \(CH\Lambda^2\). All constants are uniform.

**Decomposition.** Enlarge the nonzero set by taking the open set
\(O\) where its uncentered square maximal function exceeds a sufficiently
small fixed number \(\alpha_0>0\). By the weak maximal inequality
\(|O|\le C\Lambda\), and almost every nonzero point lies in \(O\).
All such enlargements stay near the central half, since any witnessing
square has side \(O(\sqrt\Lambda)\). Fix a dilation \(B>2\) sufficient
for the transverse support in §2 for inputs supported on the doubled
unit square, independent of the input norm. Take the maximal dyadic
subsquares \(Q_i\) of the original square such that \(4BQ_i\subset O\),
using closed dilates. They cover \(O\) up to grid conventions, their
interiors are disjoint, and \(BQ_i\) have bounded overlap. Indeed the
distance to the complement on \(BQ_i\) is comparable to the side \(a_i\),
by maximality.
A square of side \(Ca_i\) containing \(2Q_i\) and a point of \(O^c\)
therefore has nonzero area fraction at most \(\alpha_0\). Choosing
\(\alpha_0\) small gives at least half zero area even in \(2Q_i\).

Use a smooth partition on \(O\), supported on \(2Q_i\), with gradient
bounded by \(C/a_i\), obtained by normalizing dilated bumps equal to one
on \(Q_i\). The resulting pieces \(h_i\) satisfy, with
\(E_i=\int_{2Q_i}|\nabla h|^2\),
\[
 \int (a_i^{-2}|h_i|^2+|\nabla h_i|^2)\le CE_i,\qquad
 |m_i|=\left|\int(h_i)_z\right|\le Ca_i^2\sqrt{E_i},\qquad
 \sum_i(a_i^2+E_i)\le C\Lambda .                                      \tag{2}
\]
Here the first bound uses Poincaré on \(2Q_i\). The sum of the pieces
equals \(h\) in \(H^1\) by bounded overlap, convergence and a.e. equality.

**Bottom pieces.** On \(0\le z\le a_i\) go from \(h_i\) to the axial
profile \(m_i\psi_{\tau a_i}e_z\) centered at \(Q_i\), for fixed
\(0<\tau<1/10\). Subtract that profile from \(h_i\), apply §2 on scale
\(a_i\), and add the constant-in-height profile back. Energy, volume and
squared \(L^2\) cost respectively at most
\(Ca_i E_i,Ca_i^3,Ca_i^3 E_i\). The transverse support stays in a fixed
dilate \(BQ_i\) as chosen above. On any horizontal slice the squared
\(L^2\) norm of this piece is at most \(Ca_i^2 E_i\), by the
one-dimensional trace inequality in height applied before rescaling.

**Merging.** At each dyadic ancestor \(Q\) containing leaves define
\[
 A_Q=\sum_{Q_i\subseteq Q}a_i^2,\quad
 D_Q=\sum_{Q_i\subseteq Q} E_i,\quad
 m_Q=\sum_{Q_i\subseteq Q}m_i,\quad b_Q=\tau\sqrt{A_Q}.
\]
Consequently \(b_Q\le\tau\,\mathrm{side}(Q)\) and
\(|m_Q|\le C A_Q\sqrt{D_Q}\). At the root alone put \(b_Q=\sqrt\Lambda\).
Choose \(\tau\) also small enough that the root radius dominates all child
radii, using (2). The case of no leaves has the zero extension.

For a non-root square \(Q\) of side \(a\), use \(a\le z\le2a\) to move
its profile from its center to the center of its parent \(Q'\), enlarging
the radius from \(b_Q\) to \(b_{Q'}\). Interpolate the center \(c(z)\) and
the radius \(d(z)\) by the same smooth nondecreasing step in
\((z-a)/a\), constant near the ends. Set
\[
 V_z=m_Q\psi_{d(z)}(y-c(z)),\qquad
 V_y=V_z\left(c'(z)+(y-c(z))\,d'(z)/d(z)\right).                     \tag{3}
\]
This is divergence free by differentiation. Its traces are axial and
the incoming profiles at a parent sum exactly to its prescribed profile.
The support lies inside the parent, by convex interpolation of the two
disks. The first derivatives of \(c,d\) are bounded, the second ones
\(O(1/a)\), and \(d\le Ca\). Hence
\[
 |V|\le C|m_Q|/d^2,\quad |\nabla V|\le C|m_Q|/d^3,\qquad
 \int|\nabla V|^2\le Ca\,m_Q^2/b_Q^4\le CaD_Q .
\]
Volume is bounded by \(Ca b_{Q'}^2\) and squared \(L^2\) norm by
\(Ca b_{Q'}^2D_Q\). At a fixed height at most four such fields overlap
a.e. Summing at each scale gives bounds \(Ca\Lambda,Ca\Lambda\) and
\(Ca\Lambda^2\) on energy, volume and squared \(L^2\) norm respectively.
The geometric sum and (2) give the claimed total estimates.

Above any positive height the construction uses only finitely many
pieces. Traces match at each joint, with the bottom pieces from larger
leaves simply added through that height. Thus the field belongs to
\(H^1\) throughout the open layer. The sum of the bottom pieces on each
slice converges in \(L^2\) to \(h\) as \(z\downarrow0\). Indeed the tail
is uniformly small by the slice bound and bounded overlap, and each
fixed piece has the prescribed trace. At heights
\(a<z<2a\) the merging pieces have squared slice norm at most
\(C\Lambda\sum_{a_i\le a} E_i\), which tends to zero as \(a\downarrow0\).
The bottom trace is therefore exact. Accumulation of infinitely many
supports can add points only on the bottom plane. This proves the
closed-support volume bound as well.

## 4. The exterior extension

On \(\Sigma_r\) let \(q\) be the original trace minus \(P_*\), where
\(P_*\) is zero off the unit outlet disks. Its total outward flux is zero.
On each of the six caps take a fixed cutoff \(\eta_j\), one through radius
\(D\) and zero from radius \(D+1\). Use local outward normal \(n_j\)
and let
\[
 m_j=\int_{\Sigma_r}\eta_j q\cdot n_j,\qquad
 h_j=\eta_j q-m_j\psi_{\sqrt\lambda}n_j .
\]
The bumps are centered on the cap axes. Enlarge \(\lambda\) by \(r^{-2}\)
if needed to keep it positive. By §1, \(|m_j|\le C\lambda^{3/2}\).
The squared \(H^1\) norm of each subtracted bump is \(O(\lambda)\)
by scaling. Thus each \(h_j\) has zero total normal flux and tends to
zero in \(H^1\). Apply the compressed lift in §2 to each \(h_j\) in the
outward direction. Taking
\(\varepsilon=(r^{-1}+\sum_j\|h_j\|_{H^1})^{1/2}\)
makes both energy and volume \(o(1)\).

The remaining trace \(h=q-\sum_j h_j\) has zero total flux. Its support
area and squared \(H^1\) norm are \(O(\lambda)\). For the area here one
uses the measure of the nonzero set, which need not have small closure.
The gradient bound follows from the annular estimate and the hypotheses.
For its \(L^2\) norm, cover the surface with unit-scale coordinate disks
of bounded overlap.
The charts have uniform constants by smoothness and scaling. On each
disk a zero set of at least half its area gives Poincaré with uniform
constant. Summing yields \(\|h\|_2^2\le C\lambda\).

Cover the surface by a fixed finite number of graph charts scaled by \(r\).
Take a partition of unity with derivatives \(O(1/r)\), supported in the
central halves of the chart squares. Each square has side \(H=c r\)
for a sufficiently small fixed \(c>0\). In an oriented rigid frame at
its center, with third vector the outward normal, write the graph
as \(z=\gamma(y)\). It has
\[
 \gamma(0)=0,\quad \nabla\gamma(0)=0,\quad
 \gamma\le0,\quad \|\nabla^2\gamma\|_\infty\le C/r .
\]
Use the map
\[
       X(y,z)=(y,z+\chi(z/H)\gamma(y)),\qquad 0\le z\le H,           \tag{4}
\]
with \(\chi\) nonincreasing from one to zero, constant near both ends.
It maps into the exterior above the graph, is a rigid chart near the top
in physical coordinates, has uniformly bounded differential and inverse
differential, and second derivatives \(O(1/r)\).
Pull each partitioned trace back by the inverse of the Piola map
\[
                 V(X)= (DX)\widehat V/\det DX .
\]
It preserves the normal flux integral, and the new trace satisfies
the hypotheses of §3 with the same \(\Lambda=C_0\lambda\) for all charts,
for a sufficiently large fixed \(C_0\). Push forward the resulting
extensions. The change of variables in the divergence test gives
solenoidality. The energy estimate after (4) uses the bound on
\(\int(|\nabla\widehat V|^2+r^{-2}|\widehat V|^2)\), so the total volume
and energy cost is \(O(r\lambda)\).

There are now only finitely many upper ends. Each carries a radial bump
of radius \(\sqrt\Lambda\) times a signed flux \(\mu_j\) in the outward
direction. The fluxes sum to zero, and
\(|\mu_j|\le C\Lambda^{3/2}\) by (2). Choose one end as receiver.
For every other end take a smooth simple arc in the exterior, leaving
its center along its outward normal and entering the receiver center
along the negative receiver normal. Use straight segments near both
ends. Such arcs may be chosen on the fixed exterior at scale one and
then dilated by \(r\). Indeed both outward rays escape the convex body,
and one may join them outside a larger ball and smooth the corners.

In a transverse orthonormal frame along each arc transport
\(\mu_j\psi_{\sqrt\Lambda}e_z\) by the Piola map of the normal tube,
with \(z\) equal to arclength. Choose the frame smooth and constant on
the straight ends. The tubes are valid for large \(r\) by scaling a fixed
smooth embedded arc. As in (4), the maps have uniform first derivative
and inverse derivative bounds and second derivatives \(O(1/r)\).
Each tube has volume \(O(r\Lambda)\) and energy at most
\(Cr\mu_j^2/\Lambda^2=O(r\Lambda)\).
Radiality gives an exact trace at both ends in any such frame. At the
receiver the sum of incoming traces is its prescribed outward trace
because \(-\sum_{j\ne0}\mu_j=\mu_0\), with receiver indexed by zero.
The field is the sum on any overlaps. Formally each piece extended by
zero has surface terms in its distributional derivatives at the ends.
Their sum vanishes on every joint by full vector trace matching. This
also proves that intersections between different tubes cause no defect.

Consequently the sum of these extensions gives an exterior solenoidal
field \(V\) matching \(q\), with
\[
       \int |\nabla V|^2=o(1),\qquad
       |\operatorname{supp} V|\le O(r\lambda+\varepsilon)=o(1).       \tag{5}
\]
Here the closed support is compact up to \(\Sigma_r\), and points on
\(\Sigma_r\) add no volume by §3.

## 5. The open pore and the score

Inside \(rK\) keep the old field. In the exterior use \(P+V\), where
\(P\) is the straight axial field of #10683 §4. Its restriction to
\(\Sigma_r\) is exactly \(P_*\). Equal traces across the smooth surface
give local \(H^1\) regularity and divergence zero everywhere.
Moreover, \(|\nabla P|\) is bounded. The entire cross term in energy
is bounded in absolute value by
\[
        2\|\nabla P\|_\infty
             |\operatorname{supp} V|^{1/2}\|\nabla V\|_2=o(1).
\]
In particular one does not lose a factor from the length of the straight
arms.

Choose a bounded open neighborhood of \(\Sigma_r\cup\operatorname{supp}V\)
of volume \(o(1)\) by outer regularity and include all its signed
permutation images. Take its union with \(\Omega\cap rK\) and with the
three open unit cylinders in the exterior of \(\overline{rK}\).
This is an open pore \(D_r\) with the exact required symmetry.
No regularity of \(\partial\Omega\) is needed. For local no slip,
a partition of unity on the support of any fixed compact cutoff
separates the neighborhood of the seams, the interior of \(rK\), and
the exterior away from the perturbation. In the neighborhood the product
is \(H^1\) compactly supported in the pore. In the interior approximate
using the original \(H^1_0\) condition multiplied by interior cutoffs.
In the remaining exterior the ordinary zero-trace pipe profile suffices.
This proves precisely the local closure condition of #10683 §4.

For all sufficiently large \(T\) the straight arms outside \(rK\) in
\(Q_T\) have volume \(3\pi(T-2r)\) and energy \(g(T-2r)\). Indeed each
unit cylinder leaves through a planar cap at axial distance \(r\).
The retained interior has volume and energy bounded above by those
on \(Q_{2r}\). The extra pore and energy cost is \(o(1)\) by (5).
Inserting these bounds in #10683 (2) proves (1).
