# PC-91188: Single-Junction Capture of the First Subleading Correction to Optimal Low-Porosity Permeability

- **Problem**: OpenPhysics Commons `PC-91188` (*Can one junction capture the first correction to optimal permeability at low porosity?*, [issue #10683](https://github.com/OpenRSI-Foundation/physics-commons/issues/10683))
- **Author**: Bo Chen (University of Hong Kong, GitHub: `bochencs`)
- **Status**: **Proved** (complete affirmative resolution for the unrestricted open periodic pore class in `#10683`).

## Main Result

For the unrestricted class of open periodic pores of volume $3\pi L$ in the flat cubic torus $\mathbb{T}_L^3$ with signed permutation symmetry about zero and distributional incompressibility with prescribed flux $L e_1$:
$$S(L) \longrightarrow J \in (0, \infty), \qquad \lim_{C \to \infty} \liminf_{L \to \infty} S_C(L) = \lim_{C \to \infty} \limsup_{L \to \infty} S_C(L) = J,$$
where $J$ is the single-junction supremum over compact junction modifications of three unit pipes defined in `#10683` §4. In the physical units of the problem,
$$k_{\mathrm{opt}} = \frac{\phi^2}{72\pi} + \frac{J}{72\pi\sqrt{3\pi}}\phi^{5/2} + o(\phi^{5/2}).$$

## Proof Architecture and Independent Reviews

- `modules/OVERVIEW.md`: Problem conditions checklist, proof dependency map, and scope statement.
- `modules/LOCAL.md` & `modules/AXIS.md`: Local section-cost surplus estimates controlling both off-axis area and velocity-gradient energy, plus axial section compression via BV compactness.
- `modules/GLOBAL.md`: Global partition on $\mathbb{T}_L^3$, signed-permutation symmetry reduction, and extraction of the single-junction limit.
- `modules/GLUE.md`: Compact divergence-free Sobolev continuation and Whitney-dyadic merging at the seams, preserving full signed permutation symmetry and $H_0^1$ closure.
- Three independent cross-reviews: `audit/REVIEW_LOCAL_GLOBAL.md`, `audit/REVIEW_GLUE.md`, and `audit/REVIEW_ASSEMBLY.md` (checking limit order, fine branches, and seam regularity with zero blocking gaps).

## Scope Disclosure

- Pure analytic PDE proof (no numerical scripts required or used). Builds on the problem formulation and lower-bound junction functional of Zhang & Cui (`#10683` §§2–5) and proves the unrestricted upper bound without geometric restrictions. No numerical value of $J$, convergence rate, or existence of an optimal junction is asserted (none is requested by the problem).

## Repository Structure

- `paper.pdf` / `paper/main.pdf` (21 pages) and `paper/main.tex`
- `modules/` (`OVERVIEW.md`, `GLOBAL.md`, `LOCAL.md`, `AXIS.md`, `GLUE.md`)
- `audit/` (`REVIEW_LOCAL_GLOBAL.md`, `REVIEW_GLUE.md`, `REVIEW_ASSEMBLY.md`)
- `trace/session_trace.jsonl`, `AI_TRAJECTORY.md`, `CITATION.cff`, `SHA256SUMS`
