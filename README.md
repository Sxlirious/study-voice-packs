# Study voice packs

Voice files that The Study App downloads once, so that it can read aloud without a connection.

## Kokoro-82M v1.0, English, voice "Heart"

| | |
| --- | --- |
| File | `study-voice-kokoro-82m-v1-uint8f16-1.0.0.zip` ([download](https://github.com/Sxlirious/study-voice-packs/releases/tag/kokoro-82m-v1-1.0.0)) |
| Size | 98,478,594 bytes; 117,747,689 bytes unpacked |
| SHA-256 | `96ec46502d69cfc5bf69e191b7c0d1dd4d71e4106d87937c4c7092eb5d4ec3b8` |
| Licence | [Apache License 2.0](https://github.com/Sxlirious/study-voice-packs/blob/main/LICENSE) |

The zip holds the speech model, one voice, an English pronunciation dictionary, the token list, a manifest with the
SHA-256 of each of these files, and the credits with the full licence text.

### Credits

- **Model and voice:** [Kokoro-82M v1.0](https://huggingface.co/hexgrad/Kokoro-82M) by hexgrad, Apache 2.0.
- **ONNX version:** [onnx-community](https://huggingface.co/onnx-community/Kokoro-82M-v1.0-ONNX), Apache 2.0,
  file `model_uint8f16.onnx` at revision `1939ad2a8e416c0acfeecc08a694d14ef25f2231`.
- **Dictionary:** [Misaki](https://github.com/hexgrad/misaki) by hexgrad, Apache 2.0,
  revision `fba1236595f2d2bf21d414ba6e57d25256afada3`.
- **Architecture:** [StyleTTS 2](https://github.com/yl4579/StyleTTS2) by Yinghao Aaron Li et al.
- **Training data named by the model's author:** [Koniwa](https://github.com/koniwa/koniwa) `tnc`,
  [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/), and
  [SIWIS](https://datashare.ed.ac.uk/handle/10283/2353), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/),
  beside other openly licensed, public-domain and synthetic audio.

### Changes

The model, voice and dictionary files are unchanged. The token list was written as `vocab.json`, and a manifest and a
credits file were added.

This project is not affiliated with the authors above.
