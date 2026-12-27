# Gözet voices

The two Turkish voices that Gözet (Android and iPhone, by Aegean Works) downloads once and runs on the phone, with no server.
The apps download them from the branch `v1`, which is never changed:
`https://raw.githubusercontent.com/egekarse/gozet-sesler/v1/<folder>/<file>`, and check every file against `SHA256SUMS` before using it.
A new model goes on a new branch (v2 and so on); `main` holds the same files as `v1`.

| Voice in the app | Folder | Model | Licence |
|---|---|---|---|
| Ekin | `ekin/` (about 35 MB) | EMA Lightning by Canberk Aslan, converted to ONNX, weights unchanged | Apache License 2.0: `ekin/LICENSE`, `ekin/NOTICE` |
| Duru | `duru/` (about 150 MB) | yazgı-tts-1 by Erkam Kavak, converted to ONNX and quantised to int8; speaker `voices/female-04.bin` | Apache License 2.0: `duru/LICENSE`, `duru/NOTICE`, `duru/MODIFIED`, training data in `duru/ATTRIBUTION.md` |

Source of EMA Lightning: https://huggingface.co/canberkkkkkk/ema-lightning
