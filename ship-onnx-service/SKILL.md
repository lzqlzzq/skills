---
name: ship-onnx-service
description: Contract-first delivery of verified, framework-free ONNX Runtime services.
disable-model-invocation: true
---

# Ship ONNX Service

Work **contract-first**. Treat raw input, preprocessing, source tensors, the
ONNX graph, runtime outputs, postprocessing, and business decisions as separate
boundaries. Prove each boundary before optimizing or wrapping it in a server.

## Choose the branch

- **Implement**: build the complete path, stopping only at the boundary the user
  requested. Make and validate changes.
- **Audit**: inspect the existing path read-only. Report findings with evidence;
  do not fix them unless the user also asks for changes.
- **Diagnose**: replay one golden corpus through every boundary and locate the
  first divergence or latency increase before proposing a fix.

Do not use this skill for training, model selection, TensorRT, default
quantization, Kubernetes, or cloud deployment. Preserve existing business
thresholds unless recalibration is explicitly requested.

## Load conditional reference

- When raw inputs require audio, image, text, or tabular preprocessing, read the
  matching section of [modality-contracts.md](references/modality-contracts.md)
  before freezing the input contract.
- For a parity failure, production drift, provider fallback, or performance
  investigation, read [diagnostics.md](references/diagnostics.md) before
  designing experiments.
- For every export, parity audit, or numerical diagnosis, read
  [precision-validation.md](references/precision-validation.md) before choosing
  probes, metrics, or release gates.
- When the requested boundary includes HTTP or a container, read
  [serving.md](references/serving.md) before implementing that boundary.

## 1. Freeze the inference contract

Inspect the source code, checkpoint metadata, existing fixtures, and deployment
configuration. Do not ask the user for facts available in the repository.
Record:

- source artifact identity, version, and hash;
- raw-input semantics and exact preprocessing;
- every tensor name, dtype, shape, layout, and dynamic-axis range;
- model mode, precision, adapter state, and output semantics;
- postprocessing, numerical tolerances, and business decision rules.

Prefer fixed shapes when the product contract permits them. Use dynamic axes
only for dimensions the product must vary, and define their valid ranges.
Do not invent a decoder, provider, preprocessing parameter, or acceptance
tolerance when the source evidence is absent. Mark it as an unresolved contract
field; do not present illustrative code or values as the production design.
Inspect documented accuracy requirements first, then ask the user to confirm
the business output that matters, the reference path, the allowed decision
flips, and any distribution or regression error limits. If the user does not
provide release requirements, continue with measurements but mark the result
as not acceptance-gated.

**Complete when:** every field above has an explicit value or a named,
user-visible blocker; the contract distinguishes probability thresholds from
equivalent logit thresholds; and business accuracy gates are either confirmed
by the user or explicitly recorded as unresolved.

## 2. Establish one golden corpus

Use the same samples at every later boundary. Build a tensor golden corpus for
export parity, and retain the raw-input corpus when preprocessing is being
replaced or end-to-end drift is in scope. Include representative normal inputs,
valid edge cases, invalid raw inputs, and samples close to every business
decision boundary. Capture source-framework intermediates at semantic block
boundaries, not only final labels.

Keep expected outputs tied to the source artifact and preprocessing version.
Seed stochastic inputs and disable training behavior.

**Complete when:** the source path reproduces shapes, tensors, outputs, and
decisions for every golden sample across repeated runs; export comparisons can
reuse identical input tensors; and each retained invalid sample has an expected
failure class.

## 3. Isolate and export the tensor core

Keep the source framework in the build/export environment only.

- Put the source model in evaluation mode and disable gradients.
- If adapters are present, compare pre-merge and post-merge outputs on the
  golden tensors before exporting.
- Audit the export-sensitive semantics in
  [precision-validation.md](references/precision-validation.md), including
  stochastic behavior, normalization, softmax or sigmoid placement, SDPA,
  precision casts, and padding mode and length rules.
- Introduce a tensor-only export facade when the training API returns custom
  containers, accepts non-tensor arguments, or performs Python-side dynamic
  control flow.
- Export only the outputs required by the runtime contract. Keep sigmoid,
  decoding, non-maximum suppression, or other postprocessing outside the graph
  unless the frozen contract explicitly places it inside.
- Inspect ONNX input/output metadata and run the ONNX checker. Do not infer a
  successful export from file creation alone.

Pin the exporter and source-library versions. Prefer a single ONNX file when it
fits the format limit; use external data deliberately when it does not.

**Complete when:** adapter merge parity is measured when applicable; every
applicable export-sensitive semantic has evidence or a named blocker; the ONNX
graph passes structural validation; and its public tensor interface exactly
matches the frozen contract.

## 4. Climb the parity ladder

Compare adjacent boundaries rather than jumping directly from raw input to HTTP:

1. source preprocessing vs replacement preprocessing;
2. unmerged vs merged source model, when applicable;
3. merged source model vs ONNX on identical tensors;
4. reference ONNX execution vs the production runtime;
5. source end-to-end result vs production postprocessing and decisions.

Classify each output component as classification or regression, including the
heads of composite tasks. Choose the corresponding metrics and aggregation from
[precision-validation.md](references/precision-validation.md). Use elementwise
absolute and relative checks only as smoke tests. Always report distribution or
regression error, decision flips, and the source margin to each business
boundary. Do not introduce task-specific suites such as IoU, Dice, or BLEU
unless the product contract requires them.

When a rung fails, compare activations coarse-to-fine: semantic block outputs
first, the first abnormal block's norm/attention/residual/MLP boundaries next,
and individual operators only after that. Do not call an error "small" without
a confirmed gate and decision impact. Label inferred or candidate tolerances;
never substitute them for the user's business accuracy requirement.

If a rung fails, stop climbing and diagnose that rung. Do not hide a mismatch by
loosening tolerances before identifying its cause.

**Complete when:** every golden sample has recorded metrics at every applicable
rung; percentile and worst-case results are reported; every decision flip is
explained; the user-confirmed business gates pass, or the result is explicitly
reported as not acceptance-gated; and no downstream result is used to excuse an
upstream mismatch.

## 5. Build the framework-free runtime

Keep preprocessing, model execution, scoring, and transport in separate
modules. Export fragile preprocessing constants from the source implementation
instead of re-deriving them when possible.

- Load ONNX Runtime with an explicit provider order and device selection.
- Preserve the requested or existing deployment provider. If none is defined,
  compare feasible providers before selecting one.
- Validate model names, dtypes, and shapes at startup.
- Verify node placement or profile fallback; provider availability alone does
  not prove that the graph executes on that provider.
- Measure preprocessing, host-to-device transfer, inference, device-to-host
  transfer, and postprocessing separately before choosing CPU/GPU placement,
  I/O binding, batching, or locks.
- Account for transient preprocessing memory and one model copy per process.

**Complete when:** the runtime imports and executes in a clean environment
without the training framework, passes the parity ladder, and has measured cold,
warm, and per-stage latency plus peak memory at the intended concurrency.

## 6. Add transport last

If HTTP is requested, load [serving.md](references/serving.md), then keep the
handler thin: parse the request, invoke the tested runtime, map typed failures,
and return contract-defined outputs. Load and warm the model before readiness.

Benchmark the full request path separately from the model. Choose concurrency
and backpressure from measured CPU, memory, and accelerator behavior rather
than web-server defaults.

**Complete when:** the golden corpus passes through the public API, invalid
inputs map to documented client/server errors, startup and readiness reflect
model usability, and end-to-end latency is decomposed by stage.

## 7. Package only when requested

If a production image is requested, use the optional container branch in
[serving.md](references/serving.md). Keep checkpoint, exporter, training
framework, and source-framework dependencies out of the runtime stage.

**Complete when:** a clean build produces the derived ONNX artifact, the final
image starts and passes the API golden test, and inspection confirms that no
training artifact or training framework remains.

## Report the outcome

- For implementation, lead with the working boundary, validation evidence, and
  residual risks.
- For audit, order findings by severity and cite the exact violated contract
  boundary.
- For diagnosis, name the first divergent or slow boundary, the evidence that
  isolates it, and the smallest corrective action.

Never claim end-to-end parity from precomputed tensor tests, full accelerator
execution from provider availability, or service throughput from model-only
latency.
