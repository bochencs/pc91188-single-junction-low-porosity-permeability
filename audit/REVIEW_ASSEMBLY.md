# PC-091188. Checks across the four arguments

I compared the original statement and Zhang and Cui #10683 §§1–5 with
[LOCAL](LOCAL.md) f1fef2f2184f, [AXIS](AXIS.md) 024c524c50b6,
[GLOBAL](GLOBAL.md) 2f2011800bb4 and [GLUE](modules/GLUE.md)
b511ef877fd1. On December 28, 2026 at 05:40 UTC a public repository
issue search for the exact identifier PC-91188 returned only #10683.
This search and the 05:34 data cannot exclude unpublished parallel work.

* The three-column energy coefficient is \(\pi/24=1/(3g)\),
  with \(g=8/\pi\). On a signed-permutation invariant subcube
  the three column energies agree. The total cost on the full torus
  is \(R/g+2L\), and on the cut cube it is exactly \(6r-H_{2r}\).
  No factor of three enters the outlet energy of GLUE.
* LOCAL controls a sum of three clipped diagonal fluxes using one
  cost. The change of coordinates removes length at most
  \(2m_R/\Lambda\) per projection. In the tangent test the tilted
  profile is taken on the original planes. Pushing its derivative
  along \(t\mapsto\gamma t\) leaves amplitude \(m\) after integrating
  the derivative, with length multiplied by \(\gamma\ge1\).
  Therefore the cost estimate has the correct direction even with
  compression. The last norm estimate gives
  \((\sqrt3/2)^{1/3}<.954\), enough for the .99 used in GLOBAL.
* With two or more free directions, a section reaching the half cap
  has a distinct reflected partner. With one free direction, only
  transverse faces are enlarged. Thus all additional charged belts
  lie in \(F_D\), allowing the absolute belt constant to be absorbed
  by first fixing \(\eta\), then \(R\), then sending \(L\) to infinity.
  The corner mass is included. The four signed limiting fluxes in
  one direction have sum one and absolute sum at most one. AXIS
  forces each of them to be zero or a signed unit. This excludes
  a positive and a negative unit hiding in the same total flux.
  Translation by the common half period preserves the signed
  permutation group on the torus. The unrestricted comparison
  needs no envelope centered on its original axes.
* The outer arc includes the period seam. Its mean is \(O(1/L)\)
  and its variation is \(O(1/r)\). Consequently its absolute
  integral is at most its supremum to the power \(1/3\) times
  the integral of the \(2/3\) power. This yields the vanishing
  error in (G7) without assuming that the bounded exterior cost
  stays at bounded positions.
* The good radii use ordinary \(dr\) for the coarea bound, then
  \(dr/r\) for averaging \(r\lambda(r)\). Hence \(r\lambda=o(1)\),
  as needed for the chart and tube costs in GLUE. The integral of
  a full-plane omitted flux is \(O(\lambda^{3/2})\), so replacing
  it by a bump of radius \(\sqrt\lambda\) costs \(O(\lambda)\)
  in squared tangential gradient. The extension does not discard
  the separate fluxes of distant components. Near the bottom of
  each chart, Whitney tails have vanishing squared slice norm.
  Taking a finite union of rotated seam neighborhoods preserves
  the \(o(1)\) volume bound. The local no-slip approximation
  takes place before imposing divergence, as required.
* These arguments give the unrestricted upper bound \(G\le J+o(1)\).
  For each fixed junction the restoration equation in #10683 §5
  yields \(s=1-\delta/(6\pi L)+O(L^{-2})\), and its saving is
  \(L(1-s^{-4})+s^{-3}F\to F-2\delta/(3\pi)\). One fixed envelope
  suffices for that junction. This gives the lower bound with
  the specified order of limits. The trial of unmodified pipes
  has negative volume defect and zero energy saving, so \(J>0\).

I found no remaining gap in the combination under the given assumptions.
This is a mathematical review. I did not compute the value of \(J\),
reproduce the proposal's optional numerical trial, or formalize the proof.
