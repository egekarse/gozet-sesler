# Gözet voices

The two Turkish voices that Gözet (Android and iPhone, by Aegean Works) downloads once and runs on the phone, with no server.
The files are the assets of the release [v1](https://github.com/egekarse/gozet-sesler/releases/tag/v1):
`https://github.com/egekarse/gozet-sesler/releases/download/v1/<file>`. The apps check every file against `SHA256SUMS` before using it.
A release's files never change; a new model goes in a new release with a new tag.

| Voice in the app | Model | Files | Licence |
|---|---|---|---|
| Ekin | EMA Lightning by Canberk Aslan, converted to ONNX, weights unchanged | `text.onnx`, `sound.onnx`, `decoder.onnx`, `ema.json` (about 35 MB) | Apache License 2.0, see `ekin/` |
| Duru | yazgı-tts-1 by Erkam Kavak, converted to ONNX and quantised to int8 | `prefill-int8.onnx`, `step-int8.onnx`, `head-int8.onnx`, `decoder-int8.onnx`, `yazgi.json`, `voices-female-04.bin` (about 150 MB) | Apache License 2.0, see `duru/` (licence, notice, changes, training-data attribution) |

`voices-female-04.bin` is the speaker file `voices/female-04.bin` of the conversion; release file names can't hold folders.
Sources: https://huggingface.co/canberkkkkkk/ema-lightning and yazgı-tts-1 by Erkam Kavak.
