# Serving and Optional Container Boundary

## Runtime structure

Default to Python and ONNX Runtime when the repository has no established
serving language. Keep four separable modules:

1. raw-input decoding and preprocessing;
2. ONNX session ownership and tensor execution;
3. postprocessing and business scoring;
4. HTTP transport.

The transport must not duplicate tensor shape, threshold, or preprocessing
logic. Load those values from one runtime contract or generated constants and
validate them against ONNX metadata at startup.

## HTTP boundary

Define request media types, file/field names, maximum body size, duration or
dimension limits, timeouts, and response schema. Stream or spool uploads with a
hard size bound; always remove temporary files.

Use typed failures so malformed input, unsupported media, contract violations,
runtime failures, overload, and internal errors map to distinct status codes.
Do not expose filesystem paths, stack traces, or decoder command lines.

Load the model and run a representative warmup before readiness succeeds.
Keep liveness cheap and independent from external clients. Include artifact
identity in logs or a version endpoint without exposing sensitive source paths.

## Concurrency and backpressure

Measure before choosing:

- whether one ONNX session safely serves concurrent calls;
- whether model execution benefits from concurrency;
- transient preprocessing memory per request;
- accelerator memory per process and per in-flight request;
- whether a lock protects correctness or merely hides unmeasured contention.

Remember that multiple web workers load multiple model copies. Bound in-flight
work, queue explicitly when useful, and return overload promptly when the queue
is full. A synchronous Python handler may run in a thread pool, allowing several
memory-heavy preprocessors to run even when model inference is serialized.

## Observability and benchmark

Record request size, artifact version, outcome, error class, queue time, and
latency for decode, preprocess, inference, postprocess, and total request.
Avoid raw user content and direct identifiers.

Benchmark model-only and full HTTP paths separately using the same corpus.
Report cold start, first inference, warm percentiles, throughput, concurrency,
and peak memory. Do not derive service throughput as `1 / model latency` when
preprocessing, transfers, queueing, or serialization are material.

## Optional multi-stage container

Use a builder stage to:

- retrieve and validate the real source artifact rather than an LFS pointer;
- install the source framework and exporter;
- merge adapters and export ONNX;
- generate preprocessing constants and a machine-readable contract;
- run structural checks and parity checks feasible in the build environment.

Use a runtime stage to:

- install only the decoder, preprocessing libraries, ONNX Runtime, and server;
- copy the ONNX artifact, constants, contract, and runtime code;
- run as a non-root user with a bounded writable temporary directory;
- expose startup/readiness behavior that depends on successful model load.

Create a virtual environment at the same absolute path used in the runtime
image; copied console-script shebangs and environment metadata are not
relocatable by default. Pin source repositories and model revisions, and pin
base images by digest when reproducible builds are required.

Inspect the final image rather than trusting stage intent. Confirm that the
checkpoint, source code not needed at runtime, exporter, training framework,
package caches, and credentials are absent. Run one API golden test against the
built image on the target provider.
