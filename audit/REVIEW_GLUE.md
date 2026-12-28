# PC-091188. Independent check of the compact continuation

I checked modules/GLUE.md b511ef877fd1 against the junction definition of Zhang and Cui #10683 §§2,4 and GLOBAL §5. The inputs and output agree, including the sign of the incoming trace and the use of the whole zero-extended \(H^1\) class. The proof below records the checks where a small exceptional set could otherwise incur nonvanishing cost.

## 1. Data entering the lift

GLOBAL §5 gives small area and squared tangential gradient already beyond radius \(D_*-2\), on each full transverse plane. After cutting off in \(D_*-2<|x_\perp|<D_*\), Poincaré on this fixed annulus and interpolation on the torus give squared norm \(O(\lambda^2)\). The absolute integral beyond radius \(D_*\) is at most \(C\lambda^{3/2}\). Thus all six small-disk fluxes have the stated precision, even if a branch crosses a disk boundary. This also bounds the flux of each transition annulus used in GLUE §4. The full normal flux of \(u-P_*\) integrated over the boundary is zero by solenoidality and the matching fluxes of the two straight arms.

The alternative claim in GLUE §1 starting at radius \(D\) itself is consistent. On the annulus, reflection and a fixed cutoff preserve both the small nonzero area and the gradient bound, using Poincaré there before extension. Planar torsion then bounds the \(L^1\) norm there. The remainder lies in the region reached by the smooth exterior cutoff. Covering the scaled torus in finitely many charts and using the \(CL\) Poincaré constant there pays for the \(1/L\) cutoff derivatives. The stronger data furnished by GLOBAL avoid using this alternative.

## 2. Bottom trace and merging

In the fixed-size lift \(\operatorname{div}Y=f\), with compact support following from both cancellations in the one-dimensional primitives. The field \(V=(-\partial_z A,\operatorname{div}_y A)\) has zero divergence and bottom trace \((b,f)\) because \(\beta_t*b\to b\) in \(L^2\). Its possible loss of a derivative is in
\(\nabla_y\operatorname{div}_y\int_0^z\beta_t*b\,dt\).
For each frequency the multiplier has modulus at most
\[
 |\xi|^2\int_0^z C(1+t|\xi|)^{-2}\,dt\le C|\xi|.
\]
All terms therefore use just \(H^1\) data. Compressing the interval in \(z\) by a factor \(\varepsilon\), with tangential components divided by \(\varepsilon\), preserves divergence when the input tangential trace is first multiplied by \(\varepsilon\). The worst derivative costs \(\varepsilon^{-2}\), giving energy \(O(\varepsilon^{-3}\|h\|_{H^1}^2)\).

For the dyadic squares, failure of the parent enlargement produces a point of the complement within \(C_B a_i\) of \(Q_i\). The uncentered maximal criterion at that point bounds the nonzero area in \(2Q_i\) by \(C_B^2\alpha_0 a_i^2\). Choosing \(\alpha_0\) after \(B\) gives a uniform Poincaré inequality there. The enlargement of the original nonzero set stays within \(O(\sqrt\Lambda)\) of the central half, so the outer edge of the chart cannot obstruct this argument. The supports of the bottom lifts have bounded overlap by comparability of sides on the overlapping Whitney dilates.

At scale \(a_i\), the axial bump has amplitude \(O(\sqrt{E_i})\). The support has volume \(O(a_i^3)\) and energy is \(O(a_i E_i)\). Each slice has squared \(L^2\) norm \(O(a_i^2 E_i)\) by the trace inequality in the vertical variable. The bottom pieces converge to the original trace by bounded overlap and the summable tail \(\sum a_i^2 E_i\). This argument never needs zero extension of the nonzero top of an individual piece across its joining plane.

For a moving bump of radius \(d\) centered at \(c\),
\(\partial_z V_z=-\operatorname{div}_y[V_z(c'+(y-c)d'/d)]\) includes the derivative of the factor \(d^{-2}\). The nondecreasing radius is at least \(b_Q\), so the gradient estimate after (3) costs at most
\(C a m_Q^2/b_Q^4\le C a D_Q\).
The total energy at one size is bounded by \(C a\Lambda\). For volume use \(\sum b_{Q'}^2\le C\Lambda\), with parents repeated at most four times. The root exception still obeys this bound. The extra \(D_Q\) in the squared norm contributes at most \(C\Lambda\). Summation of the sizes gives \(O(H\Lambda)\) in volume and energy and \(O(H\Lambda^2)\) in squared norm. The merging slice norm tends to zero at the bottom by the tail in \(\sum E_i\). All joins at positive height match full vector traces, and the family is locally finite there. Thus the closed support bound is not affected by dense accumulation on the bottom.

## 3. Joining charts and checking the pore

A correction of flux \(m_j=O(\lambda^{3/2})\) on radius \(\sqrt\lambda\) has squared gradient integral \(O(m_j^2/\lambda^2)=O(\lambda)\). The six compressed lifts then have vanishing volume and energy with the chosen \(\varepsilon\), since \(\sum\|h_j\|^2\le(\sum\|h_j\|)^2\le\varepsilon^4\). The remainder has zero total flux and small nonzero area. The \(L^2\) estimate in unit-scale charts uses a half-area zero set in each such chart for large \(r\).

For the graph map (4) the Jacobian is \(1+\chi'(z/H)\gamma(y)/H\ge1\). The first derivatives and inverse derivatives stay bounded and the second derivatives are \(O(1/r)\). The normal-flux relation under Piola follows from cofactors or a divergence test. Thus the transformed energy includes only an extra \(O(r^{-2})\) times the squared norm, harmless by the chart bounds. The graph lifts remain exterior by convexity. There are finitely many charts, independent of \(r\).

Simple arcs at unit scale have tubular neighborhoods of fixed positive radius after choosing a smooth normal frame, and scaling by \(r\) allows all required radii. A straight end of a receiving arc points in the negative receiver normal. Its signed flux must therefore be negated in the receiver convention. The sum \(-\sum_{j\ne0}\mu_j=\mu_0\) matches the receiver. Radial bump shape gives equality of the entire traces. Superposing the finitely many tubes and charts only multiplies the energy bound by a fixed factor. Internal surface terms cancel, including when the supports overlap. The cost is \(O(r\lambda)=o(1)\), which uses the good-slice selection rather than plain convergence of the trace.

Finally the closed perturbation support and all seams have a symmetric open neighborhood of volume \(o(1)\) by outer regularity and the finite symmetry group. A compact test cutoff can be localized to that neighborhood, the original interior, and the straight pipe region. In each piece the indicated approximation is in the Sobolev closure before divergence is imposed, exactly the specified condition. The Cartesian pipe field has bounded gradient, so the perturbation cross term is \(o(1)\) by both its support volume and its energy. The straight arms have volume and energy \(3\pi(T-2r)\) and \(g(T-2r)\) in the exterior inside \(Q_T\), contributing exactly \(3(T-2r)\) to cost. The old interior lies in \(Q_{2r}\). The sign in the lower score bound (1) follows.

I found no remaining mathematical obstruction in this continuation at the stated version. This is a proof check. No numerical witness or machine formalization enters it.
