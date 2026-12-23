# finitegeom

`finitegeom` is a Lean 4 library for finite geometry, coding theory, algebraic
combinatorics, quantum information, repair theory, and combinatorial games.

## Verify

```sh
nix run .#verify
```

This restores the pinned Mathlib cache and builds every library target. The
Lean toolchain and Mathlib revision are fixed by `lean-toolchain`,
`lakefile.toml`, and `lake-manifest.json`.

## Trust boundaries

Paper-facing claims use explicit gate modules. The files under `trust/areas/`
record each gate, its terminal declarations, and expected axiom sets;
`trust/manifests/` content-addresses the corresponding source closures.

- `trust/` contains the claim boundaries, terminal ledgers, and reproducible
  axiom audit.
- `trust/manifests/arcs_complete_outside_conic.json` content-addresses
  the boundary for arcs complete outside a prescribed conic, including the
  defect identity and its discrete gap, the averaging bounds, the small-order
  witnesses, and the game-free order-eleven residual dictionary.  The
  matching-packing bounds and the exhaustive order-sixteen families are not
  part of it.
- `trust/manifests/ame_lu.json` content-addresses the stabilizer-AME rigidity
  boundary: the stabilizer dictionary and exact shortening, the arbitrary-arity
  diagonal-axis theorem, the transition atlases and intertwining criterion, the
  local-unitary to local-Clifford rigidity terminal, and the equal-phase MDS--CSS
  specialization.  Every terminal in it is a kernel proof.
- `trust/manifests/ame_lu_two_uniform.json` records the second-moment
  identity for two-uniform states and its consequences for local generators.
  The quantitative decomposition assumes explicit estimates. Its two-state
  version also assumes an exact base intertwiner.
- `trust/manifests/mds_css_transversal_groups.json` records the diagonal
  isoduality boundary: the multiplier line and nullity test, the exact
  fixed-party transversal logical group it selects, the admitted-pencil
  quotient, the syndrome geometry, and the transport divisor.
- `trust/manifests/complete_ports.json` content-addresses the bounded
  repair-port boundary: the coefficient-port object and intrinsic reconstruction
  radius, the standard-code duality bridge, minimum-port reconstruction for
  maximum distance separable codes, exact pointed transfer, completed
  projective twisted-cubic rows, and the erasure calculus in its finite
  reliability and bounded-radius forms.
- `trust/manifests/q13_passant_code.json` content-addresses normalized projective coordinates, binary incidence semantics, rank transport, and low-weight geometric reductions.
- `trust/manifests/four_shadow_recognition.json` content-addresses the order-six
  recognition theorem: proportional commutator Pfaffian and triangle cubic force
  a scalar square, with the pentagon classification of the sign matrices and the
  weighted Jacobian kernels at the conference matrix.
- `trust/manifests/clebsch_golden_return.json` content-addresses the golden
  conference operators: the middle-exterior return, the commutator Pfaffian, the
  outer six-family with the Segre and Igusa relations, the spectral-block
  comparison, and the cut dependence of the balanced exchange spectrum.
- `trust/manifests/clebsch_passages.json` content-addresses the structural
  Clebsch-passages closure: the quadratic and split pinching models, golden
  residue and Stein-chart algebra, conference and Petersen calculations,
  marked incidence and invariant-cubic comparisons, spherical moments,
  spinor square classes, and aligned two-graph reconstruction.

Large finite classifications are distributed as separately pinned certificate
packages. They are not dependencies of this human-scale library.

## Repository layout

- `CapGame/`, `FiniteGeom/`, `ProjectiveCap/`, `RelativeConicArcs/`,
  `RepairCodes/`, `RepairPorts/`, and `Sumfree/` contain Lean sources.
- `trust/` contains gate descriptions, manifests, and axiom audits.
- `TARGET_MANIFEST.json` records the complete reviewed source set.

## Citation and license

Citation metadata is in `CITATION.cff`. The source is licensed under the Apache
License 2.0; see `LICENSE`.
