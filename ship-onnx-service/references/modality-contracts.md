# Modality Contracts

Read only the section matching the raw input. Freeze each listed choice and
compare source and replacement preprocessing on the same raw samples.

## Audio

Record:

- accepted containers/codecs and selected audio stream;
- channel selection or downmix coefficients;
- decoder and resampler versions, sample rate, quality settings, and rounding;
- trim origin, exact sample count, short-input padding/rejection, and long-input
  truncation;
- STFT window values, FFT/window/hop lengths, centering, pad mode, one-sided
  behavior, and magnitude or power convention;
- filterbank values, frequency range, scale, normalization, log floor, dB
  multiplier, reference, and top-dB clipping;
- final layout, frame-count derivation, dtype, and contiguity.

Golden cases must include silence, an impulse, a tone, an ordinary recording,
an exactly sized input, one sample below and above the boundary, a longer input,
multiple codecs, and a multi-channel or multi-stream file when supported.

Compare decoded samples before comparing spectral features. Then compare STFT
power, projected features, log/dB features, final model tensors, and decisions.
An FFT size that appears small does not establish frontend cost; measure the
number of frames and peak temporary memory.

## Image

Record:

- decoder and version, EXIF orientation, color profile, alpha handling, and
  channel order;
- integer-to-float range conversion;
- resize target, aspect-ratio rule, interpolation kernel, antialias behavior,
  coordinate convention, and rounding;
- crop/pad policy and fill values;
- per-channel normalization, tensor layout, dtype, and batching.

Golden cases must include odd dimensions, portrait and landscape aspect ratios,
grayscale, alpha, EXIF rotation, values at normalization extremes, and corrupt
input. Compare decoded pixels, resized/cropped pixels, normalized tensors,
logits, and task decisions.

## Text

Record:

- tokenizer files, hashes, library version, and normalization rules;
- Unicode handling, casing, whitespace, and pre-tokenization;
- special-token insertion and segment construction;
- vocabulary and unknown-token behavior;
- truncation side, padding side/value, maximum length, and pair-input policy;
- input names, integer dtypes, attention-mask meaning, and optional token types.

Golden cases must include empty text, whitespace, Unicode normalization forms,
unknown tokens, paired inputs, an exactly full sequence, and sequences on both
sides of the truncation boundary. Compare normalized text when observable,
tokens, IDs, masks, model outputs, and decisions.

## Tabular

Record:

- feature names and order, schema version, dtypes, units, and categorical
  vocabularies;
- missing-value representation and imputation;
- scaling, clipping, transforms, and fitted-statistic hashes;
- timestamp timezone and rounding behavior;
- unknown-category and extra/missing-column policy.

Golden cases must include missing values, unseen categories, boundary numeric
values, reordered columns, timezone boundaries when applicable, and malformed
rows. Compare the ordered feature tensor before model outputs and decisions.

## Modality completion check

Do not approve a replacement frontend until:

- raw-decoder outputs and final tensors have both been compared;
- test cases cover every length, shape, or vocabulary boundary in the contract;
- discrepancies are quantified at the first differing intermediate;
- downstream model agreement is reported separately rather than used to waive
  frontend mismatch.
