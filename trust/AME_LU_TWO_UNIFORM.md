# Local generators and rigidity of two-uniform states

A two-uniform state has maximally mixed reductions on every pair of sites.
The polarized second moment measures the action of traceless local generators
on the state. Its injectivity rules out a nonzero traceless generator of a
continuous product-unitary ray symmetry.

The exact project-local closure is rooted at
`RelativeConicArcs.Gates.AMELUTwoUniformRigidity`
and consists of:

- `RelativeConicArcs.AMELU.ApproximateSymmetryDecomposition`
- `RelativeConicArcs.AMELU.EncodedPhaseResidual`
- `RelativeConicArcs.AMELU.LocalGeneratorDecomposition`
- `RelativeConicArcs.AMELU.ProductUnitaryExponential`
- `RelativeConicArcs.AMELU.RelativeIntertwinerDecomposition`
- `RelativeConicArcs.AMELU.SiteOperators`
- `RelativeConicArcs.AMELU.TwoUniformDiscreteness`
- `RelativeConicArcs.AMELU.TwoUniformIsometry`
- `RelativeConicArcs.AMELU.TwoUniformProductSymmetry`
- `RelativeConicArcs.Gates.AMELUTwoUniformRigidity`

## Formal correspondence

The local exponential identity and the splitting of each generator into
scalar and traceless parts separate the global phase from the local action.
The one-state result combines an assumed local factorization and a
quadratic growth estimate to bound the size of the exponential correction. An exact base intertwiner transports that estimate to two
states. The additional estimates compare leakage with singular-value
defects and bound the encoded phase residual under scalar compression.

## Trust boundary

The quantitative decomposition takes `ApproximateDecompositionInputs`
as a hypothesis. The relative result also requires an exact unitary
intertwiner of the two rays. It does not construct this intertwiner from
a small defect. The phase estimate assumes the scalar Gram identity.

The observed axiom set of every terminal below is contained in `Classical.choice`, `Quot.sound`, `propext`.
Source and candidate bytes are recorded in
`trust/source-manifests/ame_lu_two_uniform.json` and
`trust/manifests/ame_lu_two_uniform.json`.

## Terminals

- `RelativeConicArcs.AMELU.Multipartite.IsRayIntertwiner.mul_symmetry`
- `RelativeConicArcs.AMELU.Multipartite.IsUnitaryOperator.mul`
- `RelativeConicArcs.AMELU.Multipartite.approximate_decomposition`
- `RelativeConicArcs.AMELU.Multipartite.defectSq_mul_symmetry`
- `RelativeConicArcs.AMELU.Multipartite.defectSq_symmetry_mul`
- `RelativeConicArcs.AMELU.Multipartite.eq_zero_of_localGeneratorSum_mulVec_eq_zero`
- `RelativeConicArcs.AMELU.Multipartite.eq_zero_of_stateInner_self_eq_zero`
- `RelativeConicArcs.AMELU.Multipartite.exp_siteOperator`
- `RelativeConicArcs.AMELU.Multipartite.intertwinerDefectSq_intertwiner_mul`
- `RelativeConicArcs.AMELU.Multipartite.localGeneratorSum_eq_traceless_add_scalar`
- `RelativeConicArcs.AMELU.Multipartite.localGeneratorSum_eq_zero_of_ray_invariant`
- `RelativeConicArcs.AMELU.Multipartite.localGenerator_eq_zero_of_ray_invariant`
- `RelativeConicArcs.AMELU.Multipartite.rayIntertwiner_eigenvalue`
- `RelativeConicArcs.AMELU.Multipartite.raySymmetry_eigenvalue`
- `RelativeConicArcs.AMELU.Multipartite.relative_approximate_decomposition`
- `RelativeConicArcs.AMELU.Multipartite.stateInner_localGeneratorSum_mulVec`
- `RelativeConicArcs.AMELU.Multipartite.stateInner_self_localGeneratorSum_mulVec`
- `RelativeConicArcs.AMELU.Multipartite.tensorOperator_eq_noncommProd`
- `RelativeConicArcs.AMELU.Multipartite.tensorOperator_exp`
- `RelativeConicArcs.AMELU.Multipartite.tensorOperator_exp_eq_exp_traceless_add_scalar`
- `RelativeConicArcs.AMELU.Multipartite.tensorOperator_mul`
- `RelativeConicArcs.AMELU.Multipartite.tracelessPart_eq_zero_of_productUnitary_ray_invariant`
- `RelativeConicArcs.AMELU.norm_phaseResidual_le_generator`
- `RelativeConicArcs.AMELU.opNorm_encodedPhaseResidual_le_of_scalar_gram`
- `RelativeConicArcs.AMELU.singularValue_leakage_sandwich`
