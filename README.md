# shadowmate-assets

Data files that the ShadowMate app downloads the first time a feature needs them. They are published here, as GitHub Releases, so the app keeps working even if an upstream download moves.

## Files

| Release | File | Size | SHA-256 | Used for |
|---|---|---|---|---|
| `kokoro-v1.0` | `kokoro-v1.0.int8.onnx` | 92,361,271 bytes | `6e742170d309016e5891a994e1ce1559c702a2ccd0075e67ef7157974f6406cb` | The on-device English voice (making practice audio from English text) |

The app checks the SHA-256 after every download and uses the file only if it matches.

## Where the files come from

- `kokoro-v1.0.int8.onnx` is an unmodified copy of the file published by the [kokoro-onnx](https://github.com/thewh1teagle/kokoro-onnx) project (release `model-files-v1.0`, MIT license). It is an int8 ONNX export of [Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M) by hexgrad, which is released under the Apache License 2.0.

The copy is redistributed under the Apache License 2.0 (see `LICENSE`). Credit for the model belongs to its authors.
