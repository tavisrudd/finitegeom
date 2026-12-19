# Golden conference operators and balanced exchange: formal boundary

This boundary records the operator identities and the exchange-rigidity theorem
accompanying Tavis Rudd, *The Clebsch Cubic: Hitchin's Icosahedral Double Cover
and Conference-Matrix Rigidity* (DOI 10.5281/zenodo.21682515).

The exact project-local closure is rooted at
`RelativeConicArcs.Gates.ClebschGoldenReturn`
and consists of:

- `RelativeConicArcs.BalancedExchangeEigenvalues`
- `RelativeConicArcs.BalancedExchangeHalfCut`
- `RelativeConicArcs.BalancedExchangeRigidity`
- `RelativeConicArcs.BalancedExchangeSpectrum`
- `RelativeConicArcs.ClebschGoldenConference`
- `RelativeConicArcs.ClebschGoldenDescent`
- `RelativeConicArcs.ClebschMiddleExterior`
- `RelativeConicArcs.ClebschMiddleExteriorDiagonal`
- `RelativeConicArcs.ClebschMiddleExteriorSquare`
- `RelativeConicArcs.ClebschMiddleExteriorSquareRows012To023`
- `RelativeConicArcs.ClebschMiddleExteriorSquareRows024To045`
- `RelativeConicArcs.ClebschMiddleExteriorSquareRows123To135`
- `RelativeConicArcs.ClebschMiddleExteriorSquareRows145To345`
- `RelativeConicArcs.ClebschMiddleExteriorSupport`
- `RelativeConicArcs.ClebschOperatorShadows`
- `RelativeConicArcs.ClebschOuterJoubertFrame`
- `RelativeConicArcs.ClebschOuterMatchingFrame`
- `RelativeConicArcs.ClebschOuterSegreRelations`
- `RelativeConicArcs.ClebschTwoGraph`
- `RelativeConicArcs.ConferenceCutBlocks`
- `RelativeConicArcs.ConferenceCutSpectrum`
- `RelativeConicArcs.CrossGoldenDeterminant`
- `RelativeConicArcs.Gates.ClebschGoldenReturn`
- `RelativeConicArcs.GoldenCommutatorDeterminant`
- `RelativeConicArcs.GoldenCommutatorPfaffian`
- `RelativeConicArcs.GoldenMatchingCubics`
- `RelativeConicArcs.SegreIgusaPolar`
- `RelativeConicArcs.SubsetInclusionSums`
- `RelativeConicArcs.WeightedMatchingEvaluation`

## Formal correspondence

For the displayed order-six conference matrix the exported closure proves that
the commutator Pfaffian is four times the triangle cubic, that the determinant
of an order-six skew-symmetric matrix with vanishing diagonal is the square of
its Pfaffian, and that the middle-exterior return recovers the triangle signs.
The six signed translates of the triangle cubic satisfy both equations of the
Segre cubic threefold.  They are identified, coefficient by coefficient, with
the coloured-triangle cubics of six one-factorizations of the complete graph on
six labels, and those are the only colourings that occur.  The centered squares
satisfy the Igusa quartic relation.  Over a commutative ring with two invertible
and an invertible square root `s` of five, the triangle cubic is `10 s` times the
Pfaffian of the antisymmetric part of the block between the two eigenspaces.

For a balanced cut of a symmetric conference matrix the closure computes the
characteristic polynomial and the first two moments of the exchange operator.
It proves that for every order `2d` with `4 <= d` the second moment depends on
the cut, and that at order six the polynomial is `(X - 1/5)(X - 4/5)^2` for every
cut.  Over the real numbers the two spectral isometries used in these statements
are proved to exist.

This formal artifact does not compare the order-six Pfaffian with the
determinant of a three-by-three matrix in a chosen pair of orthonormal frames.
It proves exchange rigidity by a one-element swap descent and a count of closed
four-walks, not by the Ramsey argument printed in the paper, and it does not
assert that a conference matrix exists at any given order.

## Trust boundary

Every terminal is a kernel proof.  The finite steps are kernel `decide` on the
displayed order-six conference matrix, its twenty triangle signs, the
middle-exterior tables and the normalized one-factorizations; the remaining
steps are symbolic.  Compiled evaluation enters no terminal, so each one depends
on at most `propext`, `Classical.choice` and `Quot.sound`.  The closure contains
no generated certificate, native evaluation, imported external data, user axiom,
unsafe declaration, or admitted proof.

The observed axiom set of every terminal below is contained in `Classical.choice`, `Quot.sound`, `propext`.
Source and candidate bytes are recorded in
`trust/source-manifests/clebsch_golden_return.json` and
`trust/manifests/clebsch_golden_return.json`.

## Terminals

- `RelativeConicArcs.BalancedExchangeEigenvalues.charpoly_one_sub_smul_mul_self_eq_prod`
- `RelativeConicArcs.BalancedExchangeEigenvalues.exists_isometries_cut`
- `RelativeConicArcs.BalancedExchangeEigenvalues.exists_isometry_antifixedProjection`
- `RelativeConicArcs.BalancedExchangeEigenvalues.exists_isometry_charpoly_exchangeCompression_cut`
- `RelativeConicArcs.BalancedExchangeEigenvalues.exists_isometry_charpoly_exchangeCompression_cut_card_three`
- `RelativeConicArcs.BalancedExchangeEigenvalues.exists_isometry_fixedProjection`
- `RelativeConicArcs.BalancedExchangeEigenvalues.exists_isometry_trace_pow_two_exchangeCompression_cut`
- `RelativeConicArcs.BalancedExchangeHalfCut.alignedFourSetCount_principalBlock`
- `RelativeConicArcs.BalancedExchangeHalfCut.closedFourWalkSum_map`
- `RelativeConicArcs.BalancedExchangeHalfCut.cutMatrix_eq_submatrix`
- `RelativeConicArcs.BalancedExchangeHalfCut.cutMatrix_mul_self`
- `RelativeConicArcs.BalancedExchangeHalfCut.exists_isometry_charpoly_exchangeCompression_half`
- `RelativeConicArcs.BalancedExchangeHalfCut.exists_isometry_charpoly_exchangeCompression_half_card_three`
- `RelativeConicArcs.BalancedExchangeHalfCut.exists_isometry_trace_pow_two_exchangeCompression_half`
- `RelativeConicArcs.BalancedExchangeHalfCut.not_forall_trace_pow_two_exchangeCompression_half_eq`
- `RelativeConicArcs.BalancedExchangeHalfCut.trace_pow_four_principalBlock`
- `RelativeConicArcs.BalancedExchangeRigidity.not_forall_sum_closedFourWalkWeight_eq`
- `RelativeConicArcs.BalancedExchangeSpectrum.charpoly_compression_eq`
- `RelativeConicArcs.BalancedExchangeSpectrum.charpoly_compression_mul`
- `RelativeConicArcs.BalancedExchangeSpectrum.charpoly_exchangeCompression_cut`
- `RelativeConicArcs.BalancedExchangeSpectrum.charpoly_exchangeCompression_cut_card_three`
- `RelativeConicArcs.BalancedExchangeSpectrum.charpoly_one_sub_smul_mul_self_of_card_one`
- `RelativeConicArcs.BalancedExchangeSpectrum.charpoly_one_sub_smul_mul_self_of_card_three`
- `RelativeConicArcs.BalancedExchangeSpectrum.charpoly_one_sub_smul_mul_self_of_card_two`
- `RelativeConicArcs.BalancedExchangeSpectrum.exchangeCompression_eq`
- `RelativeConicArcs.BalancedExchangeSpectrum.exchangeOperator_cut`
- `RelativeConicArcs.BalancedExchangeSpectrum.ne_smul_one_of_card_four`
- `RelativeConicArcs.BalancedExchangeSpectrum.not_forall_alignedFourSetCount_eq`
- `RelativeConicArcs.BalancedExchangeSpectrum.sum_closedFourWalkSum_eq_alignedFourSetCount`
- `RelativeConicArcs.BalancedExchangeSpectrum.trace_exchangeCompression_cut`
- `RelativeConicArcs.BalancedExchangeSpectrum.trace_exchangeCompression_pow`
- `RelativeConicArcs.BalancedExchangeSpectrum.trace_exchangeCompression_pow_cut`
- `RelativeConicArcs.BalancedExchangeSpectrum.trace_pow_two_exchangeCompression_cut`
- `RelativeConicArcs.ClebschGoldenConference.conferenceMatrixOver_sq`
- `RelativeConicArcs.ClebschGoldenConference.conferenceMatrix_sq`
- `RelativeConicArcs.ClebschGoldenConference.conferenceMatrix_transpose`
- `RelativeConicArcs.ClebschGoldenConference.conference_triangleCubic_translate`
- `RelativeConicArcs.ClebschGoldenConference.conference_triangleSigns`
- `RelativeConicArcs.ClebschGoldenConference.pairTriangleSum_eq_zero`
- `RelativeConicArcs.ClebschGoldenConference.triangleSign_four_point`
- `RelativeConicArcs.ClebschGoldenConference.triangleSign_switch`
- `RelativeConicArcs.ClebschGoldenDescent.conference_mul_degreeTenComparison`
- `RelativeConicArcs.ClebschGoldenDescent.degreeTenComparison_det`
- `RelativeConicArcs.ClebschGoldenDescent.goldenCompanion_mul_descendedCoefficient`
- `RelativeConicArcs.ClebschGoldenDescent.goldenCompanion_sq`
- `RelativeConicArcs.ClebschGoldenDescent.normalizedReturnScalar`
- `RelativeConicArcs.ClebschMiddleExterior.commonIntersectionOneNeighbors_eq`
- `RelativeConicArcs.ClebschMiddleExterior.commonIntersectionOneNeighbors_eq_zero_iff`
- `RelativeConicArcs.ClebschMiddleExterior.complementIndex_involutive`
- `RelativeConicArcs.ClebschMiddleExterior.concatenation_bijective`
- `RelativeConicArcs.ClebschMiddleExterior.eq_complementIndex_iff`
- `RelativeConicArcs.ClebschMiddleExterior.hodgeMatrix_complement_entry`
- `RelativeConicArcs.ClebschMiddleExterior.hodgeMatrix_sq`
- `RelativeConicArcs.ClebschMiddleExterior.hodgeSign_eq_neg_one_pow_inversions`
- `RelativeConicArcs.ClebschMiddleExterior.hodgeSign_mul_complement`
- `RelativeConicArcs.ClebschMiddleExterior.middleExterior_diagonal`
- `RelativeConicArcs.ClebschMiddleExterior.middleExterior_eq_hodge_mul`
- `RelativeConicArcs.ClebschMiddleExterior.middleExterior_mod_two_eq_one_iff`
- `RelativeConicArcs.ClebschMiddleExterior.middleExterior_sq`
- `RelativeConicArcs.ClebschMiddleExterior.tripleSet_complementIndex`
- `RelativeConicArcs.ClebschOperatorShadows.matchingEvaluation_conferenceMatrix_eq_triangleCubic`
- `RelativeConicArcs.ClebschOperatorShadows.pfaffianSix_conferenceBracket_eq_four_triangleCubic`
- `RelativeConicArcs.ClebschOuterJoubertFrame.outerColouring_eq_smul_triangleSign`
- `RelativeConicArcs.ClebschOuterJoubertFrame.outerColouring_eq_triangleSign_outerConference`
- `RelativeConicArcs.ClebschOuterJoubertFrame.outerColouring_four_point`
- `RelativeConicArcs.ClebschOuterJoubertFrame.outerColouring_injective`
- `RelativeConicArcs.ClebschOuterJoubertFrame.outerColouring_sq`
- `RelativeConicArcs.ClebschOuterJoubertFrame.outerConference_apply_self`
- `RelativeConicArcs.ClebschOuterJoubertFrame.outerConference_apply_sq`
- `RelativeConicArcs.ClebschOuterJoubertFrame.outerConference_sq`
- `RelativeConicArcs.ClebschOuterJoubertFrame.outerConference_transpose`
- `RelativeConicArcs.ClebschOuterJoubertFrame.outerCubic_eq_colouringCubic`
- `RelativeConicArcs.ClebschOuterJoubertFrame.tripleLabel_injective`
- `RelativeConicArcs.ClebschOuterJoubertFrame.tripleLabel_strictMono`
- `RelativeConicArcs.ClebschOuterMatchingFrame.complementLabel_disjoint`
- `RelativeConicArcs.ClebschOuterMatchingFrame.existsUnique_of_isOneFactorization`
- `RelativeConicArcs.ClebschOuterMatchingFrame.existsUnique_outerColouring_of_isOneFactorization`
- `RelativeConicArcs.ClebschOuterMatchingFrame.exists_eq_matchingThrough`
- `RelativeConicArcs.ClebschOuterMatchingFrame.exists_perm_eq_oneFactorization`
- `RelativeConicArcs.ClebschOuterMatchingFrame.isOneFactorization_oneFactorization`
- `RelativeConicArcs.ClebschOuterMatchingFrame.matchingColouring_comp`
- `RelativeConicArcs.ClebschOuterMatchingFrame.matchingColouring_oneFactorization`
- `RelativeConicArcs.ClebschOuterMatchingFrame.oneFactorization_injective`
- `RelativeConicArcs.ClebschOuterMatchingFrame.outerCubic_eq_matchingColouringCubic`
- `RelativeConicArcs.ClebschOuterSegreRelations.sum_outerCubic`
- `RelativeConicArcs.ClebschOuterSegreRelations.sum_outerCubic_cube`
- `RelativeConicArcs.ClebschTwoGraph.reconstructed_triangle_nonroot`
- `RelativeConicArcs.ClebschTwoGraph.reconstructed_triangle_root`
- `RelativeConicArcs.ClebschTwoGraph.switch_eq_reconstructed_triangleSign`
- `RelativeConicArcs.ConferenceCutBlocks.closedFourWalkSum_eq_eight_mul_fourSetWeight`
- `RelativeConicArcs.ConferenceCutBlocks.closedFourWalkSum_eq_of_sum_eq`
- `RelativeConicArcs.ConferenceCutBlocks.closedFourWalkSum_eq_twentyFour_or_neg_eight`
- `RelativeConicArcs.ConferenceCutBlocks.closedFourWalkSum_labelled`
- `RelativeConicArcs.ConferenceCutBlocks.fourSetWeight_eq_three_or_neg_one`
- `RelativeConicArcs.ConferenceCutBlocks.mul_transpose_eq_of_sq_smul`
- `RelativeConicArcs.ConferenceCutBlocks.sum_closedFourWalkWeight_eq_add_sum_powersetCard`
- `RelativeConicArcs.ConferenceCutBlocks.trace_mul_self`
- `RelativeConicArcs.ConferenceCutBlocks.trace_pow_four`
- `RelativeConicArcs.ConferenceCutSpectrum.signedTriangle_sq`
- `RelativeConicArcs.CrossGoldenDeterminant.bracketMatrix_eq_smul_sub_transpose`
- `RelativeConicArcs.CrossGoldenDeterminant.crossGoldenBlock_sub_transpose_eq`
- `RelativeConicArcs.CrossGoldenDeterminant.goldenProjector_add_neg`
- `RelativeConicArcs.CrossGoldenDeterminant.goldenProjector_mul_self`
- `RelativeConicArcs.CrossGoldenDeterminant.goldenProjector_transpose`
- `RelativeConicArcs.CrossGoldenDeterminant.pfaffianSix_smul`
- `RelativeConicArcs.CrossGoldenDeterminant.triangleCubic_eq_ten_mul_pfaffian`
- `RelativeConicArcs.CrossGoldenDeterminant.triangleCubic_sq_eq_five_hundred_mul_det`
- `RelativeConicArcs.CrossGoldenDeterminant.triangleCubic_sq_eq_pfaffian_sq`
- `RelativeConicArcs.GoldenCommutatorDeterminant.det_conferenceBracket_eq_sixteen_triangleCubic_sq`
- `RelativeConicArcs.GoldenCommutatorDeterminant.det_eq_pfaffianSix_sq`
- `RelativeConicArcs.SegreIgusaPolar.det_bracket_outerReindex`
- `RelativeConicArcs.SegreIgusaPolar.igusa_relation_of_segre`
- `RelativeConicArcs.SegreIgusaPolar.igusa_relation_outerCubic`
- `RelativeConicArcs.SegreIgusaPolar.outerCubic_diagonal_section`
- `RelativeConicArcs.SegreIgusaPolar.powerSum_eight_of_segre`
- `RelativeConicArcs.SegreIgusaPolar.sixteen_mul_centeredSquare_outerCubic`
- `RelativeConicArcs.SegreIgusaPolar.sum_centeredSquare`
- `RelativeConicArcs.SegreIgusaPolar.sum_erase_eq_zero_of_apply_eq_zero`
- `RelativeConicArcs.SegreIgusaPolar.sum_pow_three_erase_eq_zero_of_apply_eq_zero`
- `RelativeConicArcs.SubsetInclusionSums.eq_of_sum_powersetCard_eq`
- `RelativeConicArcs.SubsetInclusionSums.eq_of_swap_invariant`
- `RelativeConicArcs.SubsetInclusionSums.eq_zero_of_sum_powersetCard_eq_zero`
- `RelativeConicArcs.SubsetInclusionSums.sum_powersetCard_insert`
