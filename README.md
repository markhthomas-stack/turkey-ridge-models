# Turkey Ridge HQ — model artifacts

Public, versioned model files for the Turkey Ridge HQ on-device wildlife AI
pipeline. Kept out of the main (private) app repo so the app can download them
at build time without authentication.

## Releases

- **`speciesnet-v4.0.1a`** — `speciesnet_v401a_crop_fp16.onnx`
  fp16 ONNX of Google SpeciesNet v4.0.1a crop classifier (EfficientNetV2-M,
  input NHWC 480×480, 2498 classes). Apache-2.0. Derived from the
  `daslearning/Google-SpeciesNet-ONNX` fp32 export.
  SHA-256 `bbd4425b05919a4be70350470f748d6b68c55d8bbec872abe97d291398856a1c`.

Provenance, reproducible build, and validation live in the app repo under
`tools/species-classifier/README.md` and `docs/adr/0013-species-classification.md`.
