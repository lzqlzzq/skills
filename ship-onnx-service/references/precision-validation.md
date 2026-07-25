# ONNX Precision Validation

Use this reference for export, parity audit, and numerical diagnosis. Start
every source-vs-ONNX comparison from identical input tensors. Validate raw-input
preprocessing separately only when that boundary is being changed or suspected.

## Contents

- [Freeze the numerical reference](#freeze-the-numerical-reference)
- [Audit export-sensitive semantics](#audit-export-sensitive-semantics)
- [Localize divergence coarse-to-fine](#localize-divergence-coarse-to-fine)
- [Measure activations](#measure-activations)
- [Measure classification outputs](#measure-classification-outputs)
- [Measure regression outputs](#measure-regression-outputs)
- [Decompose composite tasks](#decompose-composite-tasks)
- [Confirm business acceptance gates](#confirm-business-acceptance-gates)
- [Complete the precision check](#complete-the-precision-check)

## Freeze the numerical reference

Record:

- checkpoint/model and adapter identities;
- source-framework, exporter, opset, ONNX Runtime, provider, hardware, and
  precision;
- evaluation state, autocast state, deterministic settings, and random seeds;
- exact tensor names, dtypes, shapes, layouts, masks, valid lengths, and output
  selection;
- postprocessing version, class order, positive-label identity, thresholds,
  comparison inclusivity, and tie-breaking.

Use the highest-fidelity deployable source path as the reference unless the
user specifies another path. Keep source and candidate inputs byte-identical;
do not regenerate supposedly equivalent tensors in each backend.

## Audit export-sensitive semantics

Inspect source code, exported graph, and targeted probes. Do not assume
evaluation mode or a successful ONNX checker proves semantic equivalence.

### Evaluation and stochastic behavior

- Set the model and every nested module to evaluation mode.
- Find functional dropout calls whose `training` argument does not follow the
  module state.
- Disable DropPath, stochastic depth, random sampling, and training-only
  branches.
- For attention APIs, verify that dropout probability is zero during export and
  reference execution.
- Repeat identical inputs to detect residual stochastic behavior.

### Normalization

- Distinguish BatchNorm running statistics from batch statistics and verify
  frozen affine parameters.
- Match LayerNorm or RMSNorm axes, epsilon, affine/bias choices, and variance
  convention.
- Check whether reductions accumulate in FP32 under autocast or fused kernels.
- Verify folding or fusion uses the same constants and does not change the
  intended precision.

Probe constant, near-constant, low-magnitude, and large-magnitude inputs because
epsilon and accumulation differences may be invisible on ordinary samples.

### Softmax, log-softmax, and sigmoid

- Freeze whether outputs are logits, log-probabilities, probabilities, or
  calibrated scores.
- Match the reduction axis and dtype promotion.
- Verify the transform occurs exactly once across graph and postprocessing.
- Check stable formulations and behavior for large positive and negative
  values.
- For logits, account for additive-shift invariance when the downstream softmax
  is unchanged; compare centered logits as well as probabilities.

### Scaled dot-product attention

- Record query/key/value layout, head count, grouped-query behavior, scale,
  causal flag, sequence lengths, and output layout.
- Match boolean-mask polarity and additive-mask values, dtype, broadcasting,
  padding-mask composition, and fully masked-row behavior.
- Distinguish source flash, memory-efficient, or math kernels from the ONNX
  decomposition. Compare semantic attention boundaries instead of expecting
  fused-kernel internals to match.
- Test short, full, odd, and boundary sequence lengths plus masked and causal
  cases.

### Padding and valid length

Freeze padding wherever it appears in preprocessing, the model facade, or the
graph:

- padded axis, left/right or before/after amounts, target length, and the rule
  that derives them from the unpadded length;
- whether the target is an exact fixed length, a multiple, `same` output size,
  or a minimum/maximum range;
- mode such as constant, reflect, replicate/edge, circular, symmetric, or
  backend-specific `same` padding;
- constant fill value and dtype;
- placement before or after normalization, projection, positional encoding, or
  layout conversion;
- truncation/cropping side and the relationship between original, valid,
  padded, and output lengths;
- attention/loss/aggregation mask polarity, shape, broadcast rules, and whether
  padded outputs are discarded.

Do not treat `pad=N` as a complete contract. For even kernels, strides,
dilations, or odd input lengths, calculate and record asymmetric before/after
padding explicitly. Check whether ONNX `auto_pad` and explicit `pads` encode
the same rule.

Golden probes must include zero-length when valid, one element, exactly the
target length, one below and above it, odd and even lengths, and the maximum
supported length. For reflect-like modes, include the minimum length at which
the mode is valid. Compare padded tensors, masks, valid lengths, and the first
post-padding activation.

### Adapters, casts, and graph boundaries

- Compare unmerged and merged adapters before export; verify scale, rank, target
  modules, dtype, and absence of double application.
- Locate implicit FP16/BF16/FP32 casts, integer mask casts, and reductions with
  higher-precision accumulation.
- Replace Python data-dependent control flow only when its tensor semantics are
  preserved for every valid shape.
- Export only the contract-defined outputs in the documented order.

## Localize divergence coarse-to-fine

Compare identical tensors in this order:

1. model input or embedding/projection output;
2. every semantic block output;
3. the first abnormal block's pre/post normalization, attention, residual, and
   MLP boundaries;
4. individual operators inside the first abnormal boundary.

Use hooks, temporary export outputs, or split subgraphs as appropriate. Probe
semantic boundaries rather than every node at once. Compare only valid
tokens/pixels/elements when padding is masked, and report padded regions
separately when their values can influence later computation.

Stop expanding probes once the first divergent operation and its governing
semantic mismatch are demonstrated on a repeatable input.

## Measure activations

Report per-sample and structurally meaningful aggregates, not only one flattened
global average:

- cosine similarity;
- normalized L2: `||reference - candidate||2 / (||reference||2 + epsilon)`;
- SQNR: `20 * log10(||reference||2 / (||reference - candidate||2 + epsilon))`;
- error and similarity p50, p95, p99, and worst case.

For token, spatial, channel, or head dimensions, aggregate over the dimension
that preserves the failure's location. Report near-zero reference norms
separately because cosine similarity is unstable there. Elementwise `atol` and
`rtol` checks are smoke tests, not evidence of business parity.

## Measure classification outputs

Apply these metrics to binary, multiclass, multilabel, per-token, per-pixel,
per-anchor, and generated-token classification outputs over valid elements.

For every applicable output, report:

- reference and candidate logits or probabilities;
- KL divergence `KL(reference || candidate)` and, when useful, symmetric
  Jensen-Shannon divergence;
- top-1 flips and source/candidate top-1 margins;
- top-K set overlap, recall, or Jaccard for the product's K;
- p50, p95, p99, and worst case by sample, plus critical-subset results.

For binary decisions, use the deployed threshold and report flip count/rate,
signed margin to the threshold on both paths, and positive-label identity. For
multilabel outputs, report per-label threshold flips and an aggregate such as
Hamming disagreement. Do not hide a small number of near-threshold flips inside
an averaged KL value.

## Measure regression outputs

Apply regression metrics to scalar, vector, box, coordinate, dense, embedding,
and generated continuous outputs over valid elements:

- L2 and normalized L2;
- RMSE or MAE in contract units;
- absolute-error p50, p95, p99, and worst case;
- flips across product-defined bands, buckets, tolerances, or downstream
  decision boundaries.

For embeddings, also consider cosine similarity, norm ratio, pairwise-distance
drift, or neighbor top-K recall when retrieval behavior is part of the contract.
Report errors at the granularity consumed by the product; a global dense-tensor
L2 alone can conceal localized failures.

## Decompose composite tasks

Treat detection, segmentation, sequence generation, and other structured
outputs as compositions of classification and regression primitives:

- evaluate classification heads with classification metrics;
- evaluate continuous heads with regression metrics;
- respect valid-element masks and structural grouping;
- then measure the final contract-defined business decision.

Do not add IoU, Dice, BLEU, edit distance, or another task-specific metric by
default. Use one only when the user's product contract explicitly makes it an
acceptance criterion.

## Confirm business acceptance gates

Inspect existing requirements, then ask the user to confirm:

- which output and final decision matter;
- the reference model, precision, backend, artifact, and corpus;
- allowed decision-flip count or rate, including any zero-flip critical subset;
- required classification distribution/top-K limits or regression error limits;
- whether thresholds may be recalibrated or must remain frozen.

Record the answer as a release gate before claiming production equivalence.
Observed error distributions may support candidate gates, but may not define
business acceptance on the user's behalf. If requirements remain unanswered,
deliver the full measurement report and proposed gates with the status
**not acceptance-gated**.

## Complete the precision check

Complete only when:

- the reference and candidate replay identical tensor inputs;
- every applicable export-sensitive semantic has evidence or a named blocker;
- each output is mapped to classification or regression metrics;
- aggregate, percentile, worst-case, critical-subset, and decision-flip results
  are recorded;
- the first divergent boundary is localized coarse-to-fine when any gate fails;
- user-confirmed business gates pass, or the report explicitly says that
  production acceptance is unresolved.
