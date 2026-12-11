<div align="center">

# QQWorld: Quantile-Quantile Matching for World Model Regularization

**Zhoushun Yu, Xiaoyu Hu\*, Xiangyu Xu\***  
<sub>\*Corresponding author</sub>

[![arXiv](https://img.shields.io/badge/arXiv-2607.28415-b31b1b.svg)](https://arxiv.org/abs/2607.28415)
[![Checkpoints](https://img.shields.io/badge/Checkpoints-Google%20Drive-4285F4.svg)](https://drive.google.com/drive/folders/1cu_shSoA_PjaNEbxcZvEPmRCC7KUHMVG)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Built on LeWM](https://img.shields.io/badge/Built%20on-LeWM-orange.svg)](https://github.com/lucas-maes/le-wm)

</div>

**QQWorld** replaces the Epps-Pulley (EP / SIGReg) regularizer in [LeWorldModel (LeWM)](https://github.com/lucas-maes/le-wm) with **quantile-quantile matching**, achieving higher planning success rates across continuous control benchmarks.

---

## Main Results

Planning success rate (%, mean ± std across 6 seeds):

<div align="center">

| Method | Two-Room | Reacher | PushT | OGBench-Cube | Avg. |
|:---|:---:|:---:|:---:|:---:|:---:|
| LeWM | 84.33 ± 4.23 | 82.67 ± 4.42 | 84.67 ± 6.53 | 67.33 ± 5.01 | 79.75 |
| Sub-JEPA | **93.67 ± 4.27** | 81.00 ± 2.10 | 89.00 ± 5.33 | 69.00 ± 8.69 | 83.17 |
| SD-JEPA | 86.33 ± 6.12 | 85.00 ± 5.02 | 89.67 ± 4.27 | 69.67 ± 5.13 | 82.67 |
| SMWM | 88.67 ± 7.12 | 73.00 ± 4.69 | 86.00 ± 2.53 | **84.33 ± 4.97** | 83.00 |
| **QQWorld (Ours)** | **93.67 ± 3.44** | **85.33 ± 5.16** | **91.00 ± 5.76** | 70.33 ± 7.31 | **85.08** |

</div>

---

## Installation

```bash
conda create -n qqworld python=3.10 -y
conda activate qqworld
pip install 'stable-worldmodel[train,env,format]==0.1.1' 'stable-pretraining==0.1.7' 'transformers==5.8.1'
```

## Datasets

Download and extract the HDF5 datasets from [HuggingFace](https://huggingface.co/collections/quentinll/lewm), then place the `.h5` files under `$STABLEWM_HOME/datasets/` (with `cube_single_expert.h5` inside `ogbench/`). By default, `STABLEWM_HOME` points to `~/.stable_worldmodel`, which can be overridden via:

```bash
export STABLEWM_HOME=/path/to/your/storage
```

## Training

By default, training runs on a single GPU using a 100-epoch learning-rate schedule and stops after epoch 10 (`stop_after_epoch=10`). Checkpoints are saved to `$STABLEWM_HOME/checkpoints/<subdir>/qqworld/`.

```bash
# Standard QQ (batch size 128)
python train.py data=pusht subdir=pusht-qq

# Cross-Batch QQ (batch size 32, queue_size=2)
python train.py data=pusht subdir=pusht-queue \
  loader.batch_size=32 loss.mode=qq_queue loss.qq_queue.queue_size=2
```

You can switch environments via `data` (`pusht`, `tworoom`, `dmc` for Reacher, `ogb` for OGBench-Cube).

## Evaluation

Evaluate a trained checkpoint by passing its path relative to `$STABLEWM_HOME/checkpoints/`:

```bash
python eval.py -m --config-name=pusht policy=pusht-qq/qqworld/weights_epoch_10.pt seed=42,100,2026,3407,1234,4444
```

Switch environments with `--config-name` (`pusht`, `tworoom`, `reacher`, or `cube`).

### Pretrained Checkpoints

Download the pretrained checkpoints (`pusht`, `tworooms`, `reacher`, `cube`) from [Google Drive](https://drive.google.com/drive/folders/1cu_shSoA_PjaNEbxcZvEPmRCC7KUHMVG), place them under `$STABLEWM_HOME/checkpoints/`, and evaluate across all 6 seeds:

```bash
python eval.py -m --config-name=pusht policy=pusht/weights.pt seed=42,100,2026,3407,1234,4444
```

---

## Visualization

### Planning Rollouts

<p align="center">
  <img src="gifs/tworoom.gif" alt="Two-Room comparison" width="42%">
  <img src="gifs/reacher.gif" alt="Reacher comparison" width="42%">
  <br>
  <img src="gifs/pusht.gif" alt="PushT comparison" width="42%">
  <img src="gifs/cube.gif" alt="OGBench-Cube comparison" width="42%">
</p>

### Latent Space (3D PCA)

<p align="center">
  <img src="gifs/pca_4scenes.gif" alt="QQWorld Latent Space (3D PCA)" width="85%">
</p>

---

## Citation

If you find QQWorld useful in your research, please cite:

```bibtex
@article{yu2026qqworld,
  title={QQWorld: Quantile-Quantile Matching for World Model Regularization},
  author={Yu, Zhoushun and Hu, Xiaoyu and Xu, Xiangyu},
  journal={arXiv preprint arXiv:2607.28415},
  year={2026}
}
```

## Acknowledgements

This codebase is built on [LeWorldModel (LeWM)](https://github.com/lucas-maes/le-wm), `stable-worldmodel`, and `stable-pretraining`. We thank their authors for releasing the code and datasets, as well as the authors of Two-Room, PushT, Reacher, and OGBench-Cube.

## License

This project is released under the [MIT License](LICENSE), retaining the original MIT copyright notice from LeWorldModel.
