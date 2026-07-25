# ONNX Service Diagnostics

Find the **first divergent boundary**. Use the same artifact versions and golden
inputs throughout; changing inputs or artifacts between backends invalidates the
comparison.

## Accuracy or production drift

Check in this order:

1. Confirm checkpoint/model, preprocessing assets, ONNX, runtime package, and
   business-threshold identities.
2. Compare decoded or parsed raw data.
3. Compare the final preprocessed tensor.
4. Compare source model before and after adapter merge.
5. Compare the source tensor core with ONNX on identical tensors.
6. Compare reference and production ONNX Runtime execution.
7. Compare postprocessing and the final decision.

At the first failure, capture intermediate outputs around the suspected
operator using the coarse-to-fine probes required by the skill's precision
validation reference. Check state-loading warnings and constant folding after
the export-sensitive semantics have been audited.

Do not increase tolerances until the failing boundary and numerical mechanism
are known.

## Decision flips

Report raw outputs, transformed probabilities or scores, the exact threshold,
and signed threshold margins for both paths. Apply the classification metrics
and decision rules from the skill's precision validation reference.

Build a targeted corpus near the threshold. Zero flips among samples far from
the boundary is weak evidence.

## Provider placement and fallback

Separate these claims:

- the runtime package exposes an execution provider;
- the session registers that provider;
- graph nodes are assigned to that provider;
- data transfers and fallback do not dominate latency.

Enable ONNX Runtime profiling or verbose placement logs and inspect the
optimized graph when placement matters. Treat CPU fallback as a measured design
choice or a defect; never infer full accelerator execution from
`get_available_providers()`.

## Performance

Measure with synchronization appropriate to the backend:

- artifact/session load;
- first request and warmup;
- decode/parse;
- preprocessing;
- host-to-device transfer;
- model execution;
- device-to-host transfer;
- postprocessing;
- serialization and full HTTP latency.

Use deterministic sample order, separate cold and warm results, and report
median, p95, p99, min, max, throughput, and peak host/device memory. State batch
size, concurrency, worker count, input shapes, provider configuration, hardware,
and software versions.

If the model is fast but the API is slow, do not optimize the graph until the
stage measurements identify it. If concurrency degrades, measure queueing,
temporary frontend memory, model copies, transfer contention, and locks.

## Diagnostic completion check

A diagnosis is complete only when it names:

- the first divergent or slow boundary;
- a repeatable input that demonstrates it;
- measurements that exclude the adjacent boundaries;
- the responsible contract mismatch or resource bottleneck;
- the smallest corrective action and the parity/performance test that will
  verify the correction.
