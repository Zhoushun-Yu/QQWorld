<div align="center">

# QQWorld: Quantile-Quantile Matching for World Model Regularization (AAAI 2027)

**Zhoushun Yu, Xiaoyu Hu\*, Xiangyu Xu\***  
<sub>\*Corresponding author</sub>

[![arXiv](https://img.shields.io/badge/arXiv-2607.28415-b31b1b.svg)](https://arxiv.org/abs/2607.28415)
[![Checkpoints](https://img.shields.io/badge/Checkpoints-Google%20Drive-4285F4.svg)](https://drive.google.com/drive/folders/1cu_shSoA_PjaNEbxcZvEPmRCC7KUHMVG)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Built on LeWM](https://img.shields.io/badge/Built%20on-LeWM-orange.svg)](https://github.com/lucas-maes/le-wm)

</div>

**QQWorld** replaces the Epps–Pulley regularizer (SIGReg) in [LeWorldModel (LeWM)](https://github.com/lucas-maes/le-wm) with **quantile–quantile (QQ) matching** while keeping the architecture and prediction loss unchanged.

---

## Main Results

Planning success rates (%, mean ± std across six evaluation seeds).

<div align="center">

| Method | Two-Room | Reacher | PushT | OGBench-Cube | Avg. |
|:---|:---:|:---:|:---:|:---:|:---:|
| [LeWM](https://arxiv.org/abs/2603.19312) | 84.33 ± 4.23 | 82.67 ± 4.42 | 84.67 ± 6.53 | 67.33 ± 5.01 | 79.75 |
| [Sub-JEPA](https://arxiv.org/abs/2605.09241) (K = 16) | **93.67 ± 4.27** | 81.00 ± 2.10 | 89.00 ± 5.33 | 69.00 ± 8.69 | 83.17 |
| [SD-JEPA](https://arxiv.org/abs/2605.31111) | 86.33 ± 6.12 | 85.00 ± 5.02 | 89.67 ± 4.27 | 69.67 ± 5.13 | 82.67 |
| [SMWM](https://arxiv.org/abs/2606.20104) | 88.67 ± 7.12 | 73.00 ± 4.69 | 86.00 ± 2.53 | **84.33 ± 4.97** | 83.00 |
| **QQWorld (Ours)** | **93.67 ± 3.44** | **85.33 ± 5.16** | **91.00 ± 5.76** | 70.33 ± 7.31 | **85.08** |

</div>

We use the results from the [Sub-JEPA paper](https://arxiv.org/pdf/2605.09241v1#page=5) for LeWM (Table 1) and Sub-JEPA with K = 16 across all environments (Table 2).

---

## Installation

```bash
conda create -n qqworld python=3.10 -y
conda activate qqworld
pip install 'stable-worldmodel[train,env,format]==0.1.1' 'stable-pretraining==0.1.7' 'transformers==5.8.1'
```

## Datasets

By default, datasets and checkpoints are stored under `~/.stable_worldmodel`. To use a different directory, set `STABLEWM_HOME`.

```bash
export STABLEWM_HOME=/path/to/your/storage
```

Download and extract the [LeWM datasets from Hugging Face](https://huggingface.co/collections/quentinll/lewm). Place the `.h5` files in `$STABLEWM_HOME/datasets/`, with `cube_single_expert.h5` in the `ogbench/` subdirectory.

## Training

By default, training runs on one GPU for the first 10 epochs of a 100-epoch learning rate schedule (`stop_after_epoch=10`). Checkpoints are saved in `$STABLEWM_HOME/checkpoints/<subdir>/qqworld/`.

Both variants average the QQ loss over the current batch and weight it by 3.5.

```bash
# Standard QQ
python train.py data=pusht subdir=pusht-qq

# Cross-Batch QQ
python train.py data=pusht subdir=pusht-queue \
  loader.batch_size=32 loss.mode=qq_queue loss.qq_queue.queue_size=2
```

Set `data` to `pusht`, `tworoom`, `dmc` (Reacher), or `ogb` (OGBench-Cube).

## Evaluation

Following [Sub-JEPA](https://github.com/intcomp/Sub-JEPA#evaluation), we evaluate each checkpoint across six seeds. Set `policy` to the checkpoint path relative to `$STABLEWM_HOME/checkpoints/`.

```bash
python eval.py -m --config-name=pusht policy=pusht-qq/qqworld/weights_epoch_10.pt seed=42,100,2026,3407,1234,4444
```

Set `--config-name` to `pusht`, `tworoom`, `reacher`, or `cube`.

### Pretrained Checkpoints

Download the checkpoint folders (`pusht`, `tworooms`, `reacher`, `cube`) from [Google Drive](https://drive.google.com/drive/folders/1cu_shSoA_PjaNEbxcZvEPmRCC7KUHMVG) and place them in `$STABLEWM_HOME/checkpoints/`. Keep `weights.pt` and `config.json` together in each folder.

```bash
python eval.py -m --config-name=pusht policy=pusht/weights.pt seed=42,100,2026,3407,1234,4444
```

---

## Visualizations

### Selected Rollouts

<p align="center">
  <img src="gifs/tworoom.gif" alt="Two-Room comparison" width="42%">
  <img src="gifs/reacher.gif" alt="Reacher comparison" width="42%">
  <br>
  <img src="gifs/pusht.gif" alt="PushT comparison" width="42%">
  <img src="gifs/cube.gif" alt="OGBench-Cube comparison" width="42%">
</p>

### 3D PCA

<p align="center">
  <img src="gifs/pca_4scenes.gif" alt="QQWorld Latent Space (3D PCA)" width="85%">
</p>

---

## Citation

If you find QQWorld useful, please consider citing our paper.

```bibtex
@inproceedings{yu2027qqworld,
  title={QQWorld: Quantile-Quantile Matching for World Model Regularization},
  author={Yu, Zhoushun and Hu, Xiaoyu and Xu, Xiangyu},
  booktitle={Proceedings of the AAAI Conference on Artificial Intelligence},
  year={2027}
}
```

## Acknowledgements

QQWorld builds on [LeWorldModel (LeWM)](https://github.com/lucas-maes/le-wm), `stable-worldmodel`, and `stable-pretraining`. We thank the authors of these projects and the teams behind Two-Room, PushT, Reacher, and OGBench-Cube for sharing their work.

## License

QQWorld is released under the [MIT License](LICENSE) and retains LeWorldModel’s original copyright notice.
