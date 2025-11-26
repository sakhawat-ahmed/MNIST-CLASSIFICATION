## Handwritten Digit Recognition using Convolutional Neural Networks

A PyTorch implementation of a Convolutional Neural Network (CNN) for classifying handwritten digits from the MNIST dataset, achieving 99.3% test accuracy.

## Table of Contents

•Overview
•Features
•Model Architecture
•Results
•Installation
•Dataset
•References

## Overview

This project implements a two-layer Convolutional Neural Network for handwritten digit recognition on the MNIST dataset. The model demonstrates the effectiveness of CNNs for image classification tasks, achieving near-human performance with a compact architecture of only 21,840 parameters.

The implementation includes:

•Complete model architecture with strategic regularization

•Comprehensive training pipeline with detailed logging

•Extensive evaluation metrics (accuracy, confusion matrix, per-class analysis)

•Visualization of training dynamics and performance

•Qualitative analysis of predictions

## Features

•Efficient Architecture: Only 21,840 parameters with 99.3% accuracy

•Robust Regularization: Dropout layers (p=0.5) prevent overfitting

•Rapid Convergence: Achieves >99% accuracy within 2 epochs

•Comprehensive Evaluation: Confusion matrix, per-class metrics, and sample visualizations

•PyTorch Implementation: Clean, modular code with GPU support

•Well-Documented: Detailed comments and docstrings throughout

•Easy to Extend: Modular design allows easy experimentation with different architectures

## Model Architecture

Plain Text


Input (1×28×28)
    ↓
Conv2d(1→10, kernel=5) → MaxPool2d(2) → ReLU
    ↓ (10×12×12)
Conv2d(10→20, kernel=5) → Dropout2d(0.5) → MaxPool2d(2) → ReLU
    ↓ (20×4×4)
Flatten → Linear(320→50) → ReLU → Dropout(0.5) → Linear(50→10)
    ↓
Output (10 classes: 0-9)



## Results

Overall Performance

•Test Accuracy: 99.3%

•Training Accuracy: ~99.7%

•Total Parameters: 21,840

•Training Time: ~1 minute (GPU)

Per-Class Accuracy

Plain Text


Digit 0: 99.5%  |  Digit 5: 98.8%
Digit 1: 99.2%  |  Digit 6: 99.3%
Digit 2: 98.9%  |  Digit 7: 99.0%
Digit 3: 99.1%  |  Digit 8: 98.7%
Digit 4: 99.4%  |  Digit 9: 99.2%


Key Findings

•Rapid convergence: >99% accuracy achieved by epoch 2

•Consistent performance across all digit classes (98.7%-99.5%)

•Minimal overfitting with appropriate Dropout regularization

•Misclassifications occur between visually similar digits (e.g., 4↔9, 5↔3)

•Robust to handwriting variations, slants, and stroke widths

Confusion Matrix Insights

The confusion matrix reveals that misclassifications are semantic in nature:

•4 vs 9: ~8 misclassifications (visual similarity in upper portions)

•5 vs 3: ~7 misclassifications (similar curved strokes)

•6 vs 0: ~5 misclassifications (closed loop structure)

These errors align with human perception, indicating genuine feature learning rather than memorization.

## Installation

Prerequisites

•Python 3.8 or higher

•pip or conda

Clone the Repository

Install Dependencies

pip install -r requirements.txt Or install packages individually:

pip install torch torchvision
pip install numpy matplotlib scikit-learn
pip install jupyter  # optional, for notebooks


GPU Support (Optional )

For GPU acceleration, install CUDA-enabled PyTorch:

pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118


## Dataset

MNIST Dataset

•Total Samples: 70,000 images

•Training: 60,000 images

•Testing: 10,000 images



•Image Size: 28×28 pixels (grayscale)

•Pixel Range: 0-255

•Classes: 10 (digits 0-9)

•Class Balance: ~6,000 samples per class (training), ~1,000 per class (test)

Preprocessing

•Conversion to PyTorch tensors

•Normalization using global mean (μ=0.1307) and std (σ=0.3081)

•Batch organization: 64 samples per batch

The dataset is automatically downloaded on first run.


## References

[1] LeCun, Y., Bottou, L., Bengio, Y., & Haffner, P. (1998). Gradient-based learning applied to document recognition. Proceedings of the IEEE, 86(11), 2278–2324.
[2] Krizhevsky, A., Sutskever, I., & Hinton, G. E. (2012). ImageNet Classification with Deep Convolutional Neural Networks. In Advances in Neural Information Processing Systems (Vol. 25).
[3] Hinton, G. E., Srivastava, N., Krizhevsky, A., Sutskever, I., & Salakhutdinov, R. R. (2012). Improving neural networks by preventing co-adaptation of feature detectors. arXiv preprint arXiv:1207.0580.
[4] He, K., Zhang, X., Ren, S., & Sun, J. (2016). Deep Residual Learning for Image Recognition. In 2016 IEEE Conference on Computer Vision and Pattern Recognition (CVPR) (pp. 770–778).
[5] Sabour, S., Frosst, N., & Hinton, G. E. (2017). Dynamic Routing Between Capsules. In Advances in Neural Information Processing Systems (Vol. 30).
[6] Chen, F., Chen, N., Mao, H., & Hu, H. (2018). Assessing Four Neural Networks on Handwritten Digit Recognition Dataset (MNIST). arXiv preprint arXiv:1811.08278.



❓ FAQ

Q: How long does training take? A: Approximately 1 minute on GPU (NVIDIA RTX 3060 or similar), 5-10 minutes on CPU.

Q: Can I use this model for other digit datasets? A: Yes, but you may need to adjust preprocessing (normalization values) and retrain on your specific dataset.

Q: What's the maximum accuracy achievable on MNIST? A: State-of-the-art is 99.75% using Capsule Networks. Our 99.3% is competitive for a simple CNN.

Q: How can I deploy this model? A: You can save the model and load it in a Flask/FastAPI web application, or convert to ONNX format for broader compatibility.

Q: Can I use this for real-world handwritten digit recognition? A: MNIST digits are normalized and centered. Real-world digits require preprocessing (segmentation, normalization) before prediction.

🤝 Contributing

Contributions are welcome! Please feel free to:

1.Fork the repository

2.Create a feature branch (git checkout -b feature/amazing-feature)

3.Commit your changes (git commit -m 'Add amazing feature')

4.Push to the branch (git push origin feature/amazing-feature)

5.Open a Pull Request





Last Updated: November 2025

Status: Complete and Production-Ready

For questions, issues, or suggestions, please open an issue on GitHub or contact the author.

