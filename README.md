# BraTS Multi-Modal 3D UNet for Brain Tumor Segmentation

**Python | PyTorch | MONAI | BraTS 2018 | nnU-Net**

3D UNet for brain tumor segmentation (NCR/NET, Edema, Enhancing Tumor) using multi-modal MRI (T1, T1ce, T2, FLAIR). Includes cropping strategies, loss function comparison, 2D vs 3D analysis, and nnU-Net benchmarking.

---

## Key Results

| Model | Mean Dice | NCR/NET | Edema | ET |
|-------|-----------|---------|-------|-----|
| 3D UNet (Single Modality) | 0.167 | 0.043 | 0.293 | 0.165 |
| 3D UNet (Multi-Modal) | **0.576** | 0.317 | 0.699 | 0.785 |
| 2D UNet | 0.251 | 0.025 | 0.610 | 0.192 |
| nnU-Net (Benchmark) | **0.765** | 0.597 | 0.843 | 0.854 |

---

## Experiments

**Cropping Strategies to Address Class Imbalance**
- Balanced cropping increased tumor density in patches from 2% → 35.28%
- 78% of patches contained tumor vs. only 2% globally

**Loss Function Comparison**
- Cross-Entropy (0.560) > DiceCE (0.524) > Dice Loss (0.424)
- Cross-Entropy most robust for imbalanced segmentation

**2D vs 3D UNet**
- 2D UNet: Higher mean Dice but poor inter-slice continuity
- 3D UNet: Better volumetric context and smoother segmentations

---

## Technologies

- Python 3.8+
- PyTorch
- MONAI
- NumPy / SciPy
- ITK-SNAP (visualization)
- nnU-Net v2

---

## Dataset

BraTS 2018 - Multi-parametric MRI (T1, T1ce, T2, FLAIR) with voxel-wise ground truth labels for four tumor sub-regions.

---

## Usage

```bash
# Install dependencies
pip install torch monai numpy scipy nibabel

# Run multi-modal 3D UNet training
python src/task3_multi_modal.py --epochs 20 --patch_size 32 32 32

# Run loss function comparison
python src/task4_loss_functions.py --loss dicece
├── src/               # Training scripts for all tasks
├── utils/             # Data loading, metrics, visualization
├── results/           # Dice scores and segmentation outputs
└── requirements.txt   # Dependencies
