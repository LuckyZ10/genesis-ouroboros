# Method: the deterministic "channel dossier" generator

A pattern for producing per-channel analysis dossiers (units, whole-batch statistics, per-step detail, one-line notes) that stay byte-reproducible and safe to publish.

1. **Statistics are computed, never read.** Numbers are computed by a script from stored data; the model never reads measurement points, so no hallucinated number can enter the dossier.
2. **No timestamps.** Sorting, dictionary order, and tie-breaking are fixed; two runs on the same input produce byte-identical output (asserted in tests).
3. **A redaction gate that refuses to write.** The generator scans its own output for drive letters, IP shapes, and holdout wording; on a hit it errors out and writes nothing. Documents carry relative paths only.
4. **Hand-kept notes are separate from computed statistics.** A small hand-maintained file carries the one-line analysis note and the per-step flag per channel; the generator merges it with the computed statistics.
5. **Human-readable and machine-readable twins.** The same content is emitted as Markdown (for humans) and JSON (for machines).
6. **Small hand-computed fixtures lock correctness.** Statistics are checked against a mini fixture with hand-derived numbers; negative fixtures cover partition shapes that must be skipped (for example trial partitions) and alignment with the existing file-listing implementation.

Evidence: implemented and independently reviewed inside a self-evolving agent team (private-repo commits `6fccf63`, `d160cb1`).
