# Triangle and commutator-Pfaffian recognition: formal boundary

This boundary records the order-six recognition theorem accompanying Tavis Rudd,
*The Clebsch Cubic: Hitchin's Icosahedral Double Cover and Conference-Matrix
Rigidity* (DOI 10.5281/zenodo.21682515).

The exact project-local closure is rooted at
`RelativeConicArcs.Gates.FourShadowRecognition`
and consists of:

- `RelativeConicArcs.ClebschGoldenConference`
- `RelativeConicArcs.ClebschOperatorShadows`
- `RelativeConicArcs.ClebschTwoGraph`
- `RelativeConicArcs.ClebschWeightedJacobian`
- `RelativeConicArcs.ClebschWeightedJacobianActual`
- `RelativeConicArcs.ClebschWeightedJacobianFull`
- `RelativeConicArcs.FourShadowRecognition`
- `RelativeConicArcs.Gates.FourShadowRecognition`
- `RelativeConicArcs.GoldenCommutatorPfaffian`
- `RelativeConicArcs.GoldenMatchingCubics`
- `RelativeConicArcs.WeightedMatchingEvaluation`

## Formal correspondence

Let `A` be a symmetric six-by-six matrix with zero diagonal and nonzero entries
off the diagonal.  The exported closure proves that if the commutator Pfaffian
of `A` is a nonzero multiple of its triangle cubic, then `A * A` is a scalar
matrix.  For matrices with entries one and minus one it proves the converse, the
classification by the twelve labelled pentagons, and the uniqueness of the
conference matrix up to relabelling and diagonal switching.  The multiple is
then unique and equals four or minus four.  The closure also computes the
kernel of the twenty-by-fifteen rational Jacobian of each weighted
proportionality system at the conference matrix: it is the line of scalings.

This formal artifact treats order six only.  It does not classify the weighted
solutions away from the conference matrix, and the degree comparison that forces
order six is proved in the accompanying paper.

## Trust boundary

Every terminal is a kernel proof.  The finite steps are kernel decisions over the
Boolean edge parameters of the normalized sign matrices and kernel-checked
integer coefficient comparisons; the weighted converse is symbolic.  Compiled
evaluation enters no terminal, so each one depends on at most `propext`,
`Classical.choice` and `Quot.sound`.  The closure contains no generated
certificate, native evaluation, imported external data, user axiom, unsafe
declaration, or admitted proof.

The observed axiom set of every terminal below is contained in `Classical.choice`, `Quot.sound`, `propext`.
Source and candidate bytes are recorded in
`trust/source-manifests/four_shadow_recognition.json` and
`trust/manifests/four_shadow_recognition.json`.

## Terminals

- `RelativeConicArcs.ClebschGoldenConference.pairTriangleSum_eq_mul_mulApply`
- `RelativeConicArcs.ClebschWeightedJacobian.kernel_eq_scaling_of_fixed_detection`
- `RelativeConicArcs.ClebschWeightedJacobian.reducedJacobian_ker`
- `RelativeConicArcs.ClebschWeightedJacobianActual.actualDirectionalDerivative_eq`
- `RelativeConicArcs.ClebschWeightedJacobianActual.actualJacobian_ker`
- `RelativeConicArcs.ClebschWeightedJacobianActual.actualNegativeJacobian_ker`
- `RelativeConicArcs.ClebschWeightedJacobianActual.negativeDirectionalDerivative_eq`
- `RelativeConicArcs.ClebschWeightedJacobianFull.jacobian_ker`
- `RelativeConicArcs.FourShadowRecognition.cubicsProportional_eq_four_or_neg_four_of_isSignMatrix`
- `RelativeConicArcs.FourShadowRecognition.cubicsProportional_four_of_sixTests`
- `RelativeConicArcs.FourShadowRecognition.cubicsProportional_neg_four_of_sixTests`
- `RelativeConicArcs.FourShadowRecognition.cubicsProportional_neg_switchMatrix`
- `RelativeConicArcs.FourShadowRecognition.cubicsProportional_smul_iff`
- `RelativeConicArcs.FourShadowRecognition.cubicsProportional_switchMatrix_iff`
- `RelativeConicArcs.FourShadowRecognition.cubicsProportional_unique_of_isSignMatrix`
- `RelativeConicArcs.FourShadowRecognition.exists_bits_eq_of_rootNormalized`
- `RelativeConicArcs.FourShadowRecognition.exists_bits_switchMatrix_rootSwitchSign`
- `RelativeConicArcs.FourShadowRecognition.exists_mul_self_eq_scalar_of_cubicsProportional`
- `RelativeConicArcs.FourShadowRecognition.exists_nonzero_cubicsProportional_iff_conferenceSquare`
- `RelativeConicArcs.FourShadowRecognition.exists_nonzero_cubicsProportional_iff_conferenceSquare_of_isSignMatrix`
- `RelativeConicArcs.FourShadowRecognition.exists_nonzero_cubicsProportional_smul_iff_conferenceSquare`
- `RelativeConicArcs.FourShadowRecognition.exists_nonzero_cubicsProportional_smul_iff_conferenceSquare_of_isSignMatrix`
- `RelativeConicArcs.FourShadowRecognition.exists_nonzero_cubicsProportional_switchMatrix`
- `RelativeConicArcs.FourShadowRecognition.exists_relabel_switchMatrix_eq_conferenceMatrix_of_firstRowBalanced`
- `RelativeConicArcs.FourShadowRecognition.exists_scalar_mul_self_of_offDiagonal_zero`
- `RelativeConicArcs.FourShadowRecognition.exists_switchMatrix_submatrix_eq_conferenceMatrix`
- `RelativeConicArcs.FourShadowRecognition.five_sign_balances_force_inner_products`
- `RelativeConicArcs.FourShadowRecognition.isSignMatrix_normalizedSignMatrix`
- `RelativeConicArcs.FourShadowRecognition.isSignMatrix_switchMatrix`
- `RelativeConicArcs.FourShadowRecognition.matchingEvaluation_switchMatrix`
- `RelativeConicArcs.FourShadowRecognition.normalizedSignMatrix_sq_of_firstRowBalanced`
- `RelativeConicArcs.FourShadowRecognition.offDiagonal_mul_self_of_isSignMatrix`
- `RelativeConicArcs.FourShadowRecognition.pairTriangleSum_eq_zero_of_cubicsProportional`
- `RelativeConicArcs.FourShadowRecognition.pairTriangleSum_eq_zero_of_triangleCubic_translate`
- `RelativeConicArcs.FourShadowRecognition.pentagonGauge_of_firstRowBalanced`
- `RelativeConicArcs.FourShadowRecognition.pentagon_bit_classification`
- `RelativeConicArcs.FourShadowRecognition.pentagon_bits_balanced`
- `RelativeConicArcs.FourShadowRecognition.rootSwitchSign_root_row`
- `RelativeConicArcs.FourShadowRecognition.switchMatrix_mul_self_eq_iff`
- `RelativeConicArcs.FourShadowRecognition.switchMatrix_mul_switchMatrix`
- `RelativeConicArcs.FourShadowRecognition.switchMatrix_smul_one`
- `RelativeConicArcs.FourShadowRecognition.switchMatrix_switchMatrix_self`
- `RelativeConicArcs.FourShadowRecognition.switchSignProduct_mul_self`
- `RelativeConicArcs.FourShadowRecognition.triangleCubic_lastTripleBump`
- `RelativeConicArcs.FourShadowRecognition.triangleCubic_translate_of_proportional`
- `RelativeConicArcs.FourShadowRecognition.triangleMixedDifference_eq_pairTriangleSum`
- `RelativeConicArcs.FourShadowRecognition.triangleSign_ne_zero_of_isSignMatrix`
- `RelativeConicArcs.GoldenCommutatorPfaffian.matchingEvaluation_translate`
- `RelativeConicArcs.GoldenCommutatorPfaffian.pfaffianSix_bracketMatrix_eq_matchingEvaluation`
