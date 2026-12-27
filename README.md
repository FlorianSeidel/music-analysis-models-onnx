# Music analysis models in ONNX

Two models made by others, converted to ONNX for use with ONNX Runtime. Nothing was trained here. The files are attached to the [release](../../releases).

| File | What it does | Made by | Licence |
|---|---|---|---|
| `scnet-large.onnx` | splits a song into drums, bass, other and vocals | [SCNet](https://github.com/starrytong/SCNet), Weinan Tong and others | MIT |
| `all-in-one-raveform-fold3.onnx` | finds beats, first beats of bars, section borders and section names in electronic music | [All-In-One](https://github.com/mir-aidj/all-in-one), Taejun Kim and Juhan Nam, trained on [Raveform](https://mir-aidj.github.io/raveform/) | MIT |

## Sources and changes

- **SCNet-large:** converted from `SCNet-large_starrytong_fixed.ckpt` ([release v1.0.9 of Music-Source-Separation-Training](https://github.com/ZFTurbo/Music-Source-Separation-Training/releases/tag/v1.0.9)). The Fourier transform of the sound is left out of the graph and has to be done outside; the small ones inside are matrix products, and the group normalisation is calculated axis by axis. The author [confirmed](https://github.com/starrytong/SCNet/issues/35) that the weights are under MIT and that ONNX versions may be passed on.
  Input `mix_spec` [1, 4, 2049, 476], output `stems_spec` [1, 16, 2049, 476].
- **All-In-One, Raveform, fold 3:** the weights `raveform-fold3-mrkbf2f8.pth` ([model page](https://huggingface.co/taejunkim/allinone), MIT) in the ONNX graph of the [LightCut conversion](https://huggingface.co/azstorm/lightcut-music-analysis-models) (MIT) of the same network.
  Input `features` [1, 4, time, 81], 100 frames per second; outputs `beat`, `downbeat`, `section`, `function` (11 names) and `embedding`.

## Before you use them

MIT is what the makers state for code and weights. It does not settle the rights in the music the models were trained on: SCNet names MUSDB18, whose terms speak of educational use, and for Raveform we found no stated licence of the data. The files come without any warranty.

Checksums (SHA-256) are in [SHA256SUMS](SHA256SUMS), the licence texts in [LICENSES.md](LICENSES.md).
