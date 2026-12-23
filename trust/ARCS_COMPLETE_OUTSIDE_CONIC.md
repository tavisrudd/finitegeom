# Arcs complete outside a prescribed conic: library boundary

This boundary records the library accompanying the manuscript
*Arcs complete outside a prescribed conic*: the incidence geometry of arcs with
prescribed holes, the defect identity and its consequences, the asymptotic and
averaging arguments, and the exact small-order values.

The exhaustive order-sixteen transition, row, and leaf families are absent from
this repository.  They are distributed by the separately pinned
`finitegeom-q16-certificates` package, which depends on this library in one
direction.  That package supplies the exhaustive classification and proves the
exact order-sixteen exclusion and the value of the completion threshold; the
closure exported here proves the two-sided bound alone.

The exact project-local closure is rooted at
`RelativeConicArcs.Gates.ArcsCompleteOutsideConic`
and consists of:

- `CapGame.BuildGame`
- `CapGame.GraphMirror`
- `CapGame.Mirror`
- `ProjectiveCap.Grid`
- `ProjectiveCap.PlaneAffineChart`
- `ProjectiveCap.PlaneTransitivity`
- `ProjectiveCap.Projective`
- `ProjectiveCap.Sym2ConicBridge`
- `RelativeConicArcs.Affine`
- `RelativeConicArcs.Arc`
- `RelativeConicArcs.Asymptotic`
- `RelativeConicArcs.Averaging`
- `RelativeConicArcs.Certificate`
- `RelativeConicArcs.CodingBridge`
- `RelativeConicArcs.Conic`
- `RelativeConicArcs.ConicSecantInvolution`
- `RelativeConicArcs.Defect`
- `RelativeConicArcs.EqualityConsequences`
- `RelativeConicArcs.EvaluationObstruction`
- `RelativeConicArcs.ExampleChecks.Q11`
- `RelativeConicArcs.ExampleChecks.Q16`
- `RelativeConicArcs.ExampleChecks.Q16Arc`
- `RelativeConicArcs.ExampleChecks.Q16Coverage`
- `RelativeConicArcs.ExampleChecks.Q16CoverageA`
- `RelativeConicArcs.ExampleChecks.Q16CoverageB`
- `RelativeConicArcs.ExampleChecks.Q16CoverageC`
- `RelativeConicArcs.ExampleChecks.Q16CoverageD`
- `RelativeConicArcs.ExampleChecks.Q16CoverageTail`
- `RelativeConicArcs.ExampleChecks.Q16Disjoint`
- `RelativeConicArcs.ExampleChecks.Q5`
- `RelativeConicArcs.ExampleChecks.Q8`
- `RelativeConicArcs.ExampleChecks.Q9`
- `RelativeConicArcs.Examples`
- `RelativeConicArcs.FiniteFields`
- `RelativeConicArcs.Gates.ArcsCompleteOutsideConic`
- `RelativeConicArcs.KleinFourOrbitCongruence`
- `RelativeConicArcs.MatchingDesignRigidity`
- `RelativeConicArcs.Moments`
- `RelativeConicArcs.Nucleus`
- `RelativeConicArcs.OddSixArcLineBound`
- `RelativeConicArcs.ParametrizedHoles`
- `RelativeConicArcs.Plane`
- `RelativeConicArcs.ProjectiveBridge`
- `RelativeConicArcs.Q11Coding`
- `RelativeConicArcs.Q11NonGRS`
- `RelativeConicArcs.Q11Residual`
- `RelativeConicArcs.Q11SemanticBase`
- `RelativeConicArcs.Q11SemanticDistribution`
- `RelativeConicArcs.Q11SemanticIndexCases`
- `RelativeConicArcs.Q11SemanticLeaders`
- `RelativeConicArcs.Q11SemanticOneAvoidance`
- `RelativeConicArcs.Q11SemanticOneRep`
- `RelativeConicArcs.Q11SemanticPairAvoidance`
- `RelativeConicArcs.Q11SemanticPairRep`
- `RelativeConicArcs.Q11SemanticPairRepA`
- `RelativeConicArcs.Q11SemanticPairRepB`
- `RelativeConicArcs.Q11SemanticPairRepC`
- `RelativeConicArcs.Q11SemanticPairRepD`
- `RelativeConicArcs.Q11SemanticRayData`
- `RelativeConicArcs.Q11SemanticSpectrum`
- `RelativeConicArcs.Q11SemanticSynthesis`
- `RelativeConicArcs.Q11SemanticTwoRep`
- `RelativeConicArcs.Q11SemanticTwoRepA`
- `RelativeConicArcs.Q11SemanticTwoRepB`
- `RelativeConicArcs.Q11SemanticTwoRepC`
- `RelativeConicArcs.Q11SemanticTwoRepD`
- `RelativeConicArcs.QuadraticLineTriangleObstruction`
- `RelativeConicArcs.Results`
- `RelativeConicArcs.SyndromeGeometry`
- `RelativeConicArcs.TangentPairFourGroup`
- `RelativeConicArcs.UncoveredLocusReconstruction`
- `RelativeConicArcs.ZeroDefectConicInvariance`

## Formal correspondence

The closure develops arcs of a projective plane that are complete outside a
prescribed conic: such an arc is disjoint from the conic, and every point outside
the arc and the conic lies on one of its secants.  The threshold in question is
the least size of such an arc over a field of given order.

The terminals cover the secant moments, the defect identity for arbitrary
prescribed holes with its equality criterion, and the coverage and stability
bounds.  They split the scaled defect into a multiple of an integer that depends
only on the arc and a contribution from the holes, and they prove that for an
arc of size `k >= 4` the scaled defect is zero or at least `floor(k/2) - 1`.
Further terminals give lower bounds for the threshold and their additive
asymptotic form, the complete-affine case, the reconstruction of an arc from its
uncovered locus, the matchings formed by concurrent secants with exact counts at
zero defect, the possible plane orders at zero defect, and evaluation
obstructions for linear systems and ternary quadratics.

The averaging argument bounds the threshold by the size of an ordinary complete
arc when that size is at most the field order; one of its terminals takes the
existence of a small complete arc, known from the literature, as a hypothesis.
Checked witnesses and the lower bounds give the exact threshold at orders five,
eight, nine, and eleven.

The closure also contains modules that are not represented among the terminals:
the coding interpretation of the order-eleven witness, the parametrized-hole
validity predicate, and the identification of the order-eleven residual conflict
graph with the icosahedral graph.  The residual results are stated without
games.  General lemmas on finite building games are in the closure because the
residual analysis uses their conflict-graph definitions.  The projective cap game
and the game-theoretic form of hole localization are not in the closure.

The matching-packing bounds and the order-thirteen, seventeen, and nineteen
witnesses belong to the separate boundary described in
`trust/ARCS_COMPLETE_OUTSIDE_CONIC_ADDITIONS.md`.

The order-sixteen threshold value itself is not proved here.  The declaration
`RelativeConicArcs.Examples.rhoC_GF16_bounds` of the closure, which is not a
terminal, places it between eight and nine; the exact value follows from the
exhaustive classification distributed by the certificate package named above.

## Trust boundary

Every terminal is a kernel proof, and finite checks use kernel reduction.  The
closure contains no user axiom, unsafe declaration, admitted proof, or native
evaluation, and it does not depend on an external certificate package.  The trust
registry permits no axiom in this area beyond the standard ones listed below.  The
hypothesis taken from the literature is an explicit hypothesis of the terminal
that uses it.

The observed axiom set of every terminal below is contained in `Classical.choice`, `Quot.sound`, `propext`.
Source and candidate bytes are recorded in
`trust/source-manifests/arcs_complete_outside_conic.json` and
`trust/manifests/arcs_complete_outside_conic.json`.

## Terminals

- `RelativeConicArcs.Averaging.exists_completeOutside_of_completeArc`
- `RelativeConicArcs.Averaging.rhoC_le_of_kimVuBound`
- `RelativeConicArcs.Averaging.rhoC_le_t2`
- `RelativeConicArcs.Certificate.check_sound`
- `RelativeConicArcs.Certificate.rawArc_iff_projectiveCap`
- `RelativeConicArcs.Conic.NonsingularConic.finite_lower_bound`
- `RelativeConicArcs.Conic.completeOutside_bound_general`
- `RelativeConicArcs.Conic.eventually_lt_centered`
- `RelativeConicArcs.Conic.rhoC_explicit_additive_lower_bound`
- `RelativeConicArcs.Examples.rhoC_GF8`
- `RelativeConicArcs.Examples.rhoC_GF9`
- `RelativeConicArcs.Examples.rhoC_ZMod11`
- `RelativeConicArcs.Examples.rhoC_ZMod5`
- `RelativeConicArcs.Examples.rho_points_ZMod5`
- `RelativeConicArcs.TangentPairFourGroup.even_standardConic_zeroDefect_charTwo_order`
- `RelativeConicArcs.TangentPairFourGroup.no_upper_even_equality_branch`
- `RelativeConicArcs.canonical_reconstruction`
- `RelativeConicArcs.completeAffine_bound`
- `RelativeConicArcs.completeAffine_bound_eq_iff`
- `RelativeConicArcs.completeAffine_equality_order`
- `RelativeConicArcs.concurrenceCenter_pointIndex_eq_half`
- `RelativeConicArcs.concurrenceCentersOnPair_card_eq_quotient`
- `RelativeConicArcs.concurrenceCentersOnPair_card_mul_sub_one`
- `RelativeConicArcs.concurrenceCenters_card_eq_quotient`
- `RelativeConicArcs.concurrenceCenters_card_mul_choose_half`
- `RelativeConicArcs.concurrence_matching_injective`
- `RelativeConicArcs.coverage_bound`
- `RelativeConicArcs.disjoint_arcPairs_existsUnique_concurrence`
- `RelativeConicArcs.eq_of_ordinaryUncovered_eq`
- `RelativeConicArcs.eq_zero_of_evaluationMap_injective`
- `RelativeConicArcs.evaluation_eq_zero_of_eq_sum`
- `RelativeConicArcs.even_completeOutside_zeroDefect_order_spectrum`
- `RelativeConicArcs.exists_secantDeletionSet`
- `RelativeConicArcs.first_secant_moment`
- `RelativeConicArcs.half_le_scaledDefect_of_one_le_intrinsicDefect`
- `RelativeConicArcs.half_mul_intrinsicDefect`
- `RelativeConicArcs.intrinsicDefect_nonneg`
- `RelativeConicArcs.linesAboveUncoveredThreshold_eq_secants`
- `RelativeConicArcs.odd_completeOutside_zeroDefect_order_spectrum`
- `RelativeConicArcs.odd_standardConic_zeroDefect_charTwo_order`
- `RelativeConicArcs.pointIndex_le_half_card`
- `RelativeConicArcs.scaledDefect_eq_half_mul_intrinsicDefect_add_sum`
- `RelativeConicArcs.scaledDefect_eq_half_sub_one_mul_card_of_intrinsicDefect_eq_zero`
- `RelativeConicArcs.scaledDefect_eq_remainders`
- `RelativeConicArcs.scaledDefect_eq_zero_iff`
- `RelativeConicArcs.scaledDefect_eq_zero_or_half_sub_one_le`
- `RelativeConicArcs.scaledDefect_eq_zero_or_half_sub_two_le`
- `RelativeConicArcs.scaledDefect_mono_holes`
- `RelativeConicArcs.second_secant_moment`
- `RelativeConicArcs.stability_bound`
- `RelativeConicArcs.stabilizes_iff_stabilizes_ordinaryUncovered`
- `RelativeConicArcs.ternaryQuadratic_eq_zero_of_standardLine_and_offLineTriangle`
- `RelativeConicArcs.two_mul_badConcurrenceEdgeCount_le`
- `RelativeConicArcs.uncovered_bound`
- `RelativeConicArcs.verticesOfLineFamily_secants_eq`
