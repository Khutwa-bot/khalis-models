# Khalis models

Model files that the Khalis app downloads once, on first use, and then runs entirely on the phone. Nothing a person records or types in Khalis is sent anywhere.

## ggml-base-ar-quran-q8_0.bin

Used by **Recite and check**, which listens while someone recites an ayah from memory and checks each word against the Tanzil text.

| | |
| --- | --- |
| File | `ggml-base-ar-quran-q8_0.bin`, attached to the [v1 release](../../releases/tag/v1) |
| Size | 81,768,585 bytes |
| SHA-256 | `72194195f7d280adebec57acf2c6e01e209484322ec1cec21c275a3c0b1e3d77` |
| Original model | [tarteel-ai/whisper-base-ar-quran](https://huggingface.co/tarteel-ai/whisper-base-ar-quran) by Tarteel AI |
| Based on | [openai/whisper-base](https://huggingface.co/openai/whisper-base) by OpenAI (MIT licence) |
| Licence | Apache License 2.0, see [LICENSE](LICENSE) |
| Runs with | [whisper.cpp](https://github.com/ggml-org/whisper.cpp) (MIT licence) |

### Attribution

whisper-base-ar-quran is Copyright Tarteel AI and is licensed under the Apache License, Version 2.0. It is a fine-tune of OpenAI's Whisper base model on Quran recitation. Tarteel describes it as an older, archived model that is not the one used in the Tarteel app.

### Changes from the original

The weights are not retrained or edited. The file was converted to whisper.cpp's format and quantised to 8 bits:

1. Downloaded `pytorch_model.bin` and its tokenizer and config files from the Hugging Face repository above.
2. Converted with whisper.cpp v1.9.6 (`models/convert-h5-to-ggml.py`, commit `96ec4d9823e9d0211944172da35f9f29134af990`), using OpenAI's `mel_filters.npz`. The converter reads `max_length` (1024 in the original config, a generation setting) as the decoder's context size. It was set to 448, the model's `max_target_positions`, in a copy of `config.json` so the converted file matches the weights.
3. Quantised with `whisper-quantize … q8_0`.

### Accuracy

This was measured in December 2026 against 48 ayahs recited by Mishary Alafasy, Mahmoud Khalil al-Husary and Mohamed Siddiq al-Minshawi (144 recordings). The ayahs came from Al-Fatiha, Al-Baqarah 255, Al-Kahf, Ya-Sin, Al-Mulk, An-Naba, Al-Asr, Al-Ikhlas, Al-Falaq and An-Nas. Khalis's checker accepted every recording, and 98.9% of words were matched to the Tanzil text. These are clean studio recitations, so expect lower accuracy from an everyday voice on a phone microphone.
