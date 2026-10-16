# Deep Learning Fundamentals — Experiment Log

## Environment
- **Python:** 3.14.0.
- **PyTorch:** 2.14.1 (**torchvision:** 0.29.1).
- **Device:** Apple MPS.
- **Seed:** 42 (seed 123 in the reproducibility check). Deterministic algorithms enabled.

## Dataset and preprocessing
- **Dataset:** Original MNIST handwritten digits (standard IDX dataset, without a numbered release), loaded using [`torchvision.datasets.MNIST`](https://docs.pytorch.org/vision/main/generated/torchvision.datasets.MNIST.html) (see [original dataset page](http://yann.lecun.com/exdb/mnist/) and [source files and checksums](https://docs.pytorch.org/vision/main/_modules/torchvision/datasets/mnist.html)).
- **Train/validation/test split:** 55,000 / 5,000 / 10,000 images; fixed validation split using seed 42.
- **Input transformation:** `ToTensor()`, converting grayscale images into tensors of shape `(1, 28, 28)` with values between 0 and 1.

## Model
- **Architecture:**
  - FFNN: `Flatten → Linear(784, 128) → ReLU → Linear(128, 10)`.
  - CNN: `Conv2d(1, 8, 3) → ReLU → MaxPool2d(2) → Conv2d(8, 16, 3) → ReLU → MaxPool2d(2) → Flatten → Linear(784, 10)`.
- **Parameter count:** FFNN: 101,770; CNN: 9,098.

## Training configuration
- **Optimizer:** SGD with cross-entropy loss.
- **Learning rate:** 0.05 baseline (tested 0.005, 0.05, 0.5).
- **Batch size:** 64 baseline (tested 32 and 256). 
- **Epochs:** 3 baseline; 20 for the 2,000-image subset.

## Results

**Table 1. Three-epoch baseline (seed 42; batch size 64).**

| Model | Training loss | Validation accuracy | Test accuracy |
|:--|--:|--:|--:|
| FFNN | 0.2487 | 92.92% | 93.57% |
| CNN | 0.0940 | 96.46% | 97.10% |

**Table 2. CNN hyperparameter runs (3 epochs, seed 42).**

| Setting | Training loss | Validation accuracy | Runtime |
|:--|--:|--:|--------:|
| LR 0.005, batch 64 | 0.3166 | 90.36% |       — |
| LR 0.05, batch 64 | 0.0940 | 96.46% |       — |
| LR 0.5, batch 64 | 2.3030 | 11.04% |       — |
| LR 0.05, batch 32 | 0.0742 | 97.40% | 19.44 s |
| LR 0.05, batch 256 | 0.1907 | 94.84% |  9.99 s |

- **Relevant plots:** Training and validation curves, learning-rate and batch-size comparisons, convolutional filter visualizations, and 20-epoch loss curves used to examine possible overfitting.

## Interpretation
- **Evidence of underfitting/overfitting:** With learning rate 0.005, the CNN learned more slowly. With learning rate 0.5, it failed to learn effectively. In the 20-epoch experiment using 2,000 images, validation accuracy peaked at 93.34% in epoch 19 and decreased to 92.60% in epoch 20, suggesting possible overfitting.
- **Optimization stability:** Learning rate 0.05 gave the best results among the tested values. Repeating the experiment with seed 42 produced identical validation accuracy (96.46%). Seed 123 gave 96.82%, a difference of 0.36 percentage points.
- **Main comparison:** The CNN outperformed the FFNN by 3.53 percentage points in test accuracy. Batch size 32 achieved higher validation accuracy (97.40%), while batch size 256 was faster (9.99 s vs. 19.44 s).
- **Limitations:** Results come from MNIST and one fixed validation split, so they may not generalize to other datasets. Three training epochs may not capture eventual convergence. Runtime was measured in two runs per configuration, but system load was not controlled. The single late-epoch validation decline is insufficient to confirm persistent overfitting.

**References:** [LeCun et al. (1998), *Proc. IEEE*](https://doi.org/10.1109/5.726791); [Deng (2012), *IEEE Signal Processing Magazine*](https://doi.org/10.1109/MSP.2012.2211477); [torchvision MNIST documentation](https://docs.pytorch.org/vision/main/generated/torchvision.datasets.MNIST.html).