# Deep Learning Fundamentals — Experiment Log

## Environment
- **Python:** 3.14.0
- **PyTorch:** 2.14.1 (torchvision 0.29.1)
- **Device:** Apple MPS
- **Seed:** 42, with deterministic algorithms enabled.

## Dataset and preprocessing
- **Dataset:** Original MNIST handwritten digits (no official numbered version; Zenodo archival version v1).
- **Train/validation/test split:** 55,000 / 5,000 / 10,000 images.
- **Input transformation:** `ToTensor()`, converting grayscale images into tensors of shape `(1, 28, 28)` with values between 0 and 1.

## Model
- **Architecture:**
  - FFNN: Flatten → Linear(784, 128) → ReLU → Linear(128, 10).
  - CNN: Conv2d(1, 8, 3) → ReLU → MaxPool2d(2) → Conv2d(8, 16, 3) → ReLU → MaxPool2d(2) → Flatten → Linear(784, 10).
- **Parameter count:** FFNN: 101,770; CNN: 9,098.

## Training configuration
- **Optimizer:** SGD with cross-entropy loss.
- **Learning rate:** 0.05 (baseline); tested 0.005, 0.05, and 0.5.
- **Batch size:** 64 (baseline); compared 32 and 256.
- **Epochs:** 3 (baseline); 20 for the optional overfitting experiment.

## Results
- **Final training loss:** FFNN: 0.2487; CNN: 0.0940.
- **Final validation accuracy:** FFNN: 92.92%; CNN: 96.46%.
- **Final test accuracy:** FFNN: 93.57%; CNN: 97.10%.
- **Relevant plots:** FFNN training loss and validation accuracy; CNN filters; learning-rate and batch-size comparisons; training and validation loss over 20 epochs.

## Interpretation
- **Evidence of underfitting/overfitting:** With learning rate 0.005, the CNN learned more slowly. With learning rate 0.5, it failed to learn effectively. In the 20-epoch experiment using 2,000 images, validation accuracy peaked at 93.34% in epoch 19 and decreased to 92.60% in epoch 20, suggesting possible overfitting.
- **Optimization stability:** Learning rate 0.05 gave the best results among the tested values. Repeating the experiment with seed 42 produced identical validation accuracy (96.46%). Seed 123 gave 96.82%, a difference of 0.36 percentage points.
- **Main comparison:** The CNN outperformed the FFNN by 3.53 percentage points in test accuracy. Batch size 32 achieved higher validation accuracy 97.40%, while batch size 256 was faster (10.12 s vs. 19.90 s).
- **Limitations:** Baseline models were trained for only three epochs. Experiments used one dataset and a fixed validation split. Runtime was measured once per batch size.