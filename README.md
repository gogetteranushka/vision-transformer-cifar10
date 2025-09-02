# vision-transformer-cifar10

# Vision Transformer for CIFAR-10 Classification

This project implements an improved Vision Transformer (ViT) model for image classification on the CIFAR-10 dataset, demonstrating how ViT can outperform traditional Convolutional Neural Networks (CNNs) with proper optimization.

## Overview

Vision Transformers represent a paradigm shift in computer vision, applying the transformer architecture originally developed for natural language processing to image data. This implementation shows how to adapt and optimize Vision Transformers for smaller image datasets like CIFAR-10 (32×32 pixel images).

## Key Features

- **Optimized Vision Transformer** implementation for small images (CIFAR-10)
- **Enhanced patch representation** using 4×4 patches instead of traditional 8×8
- **Data augmentation** techniques to improve model generalization
- **Label smoothing** to prevent overconfidence in predictions
- **Learning rate scheduling** with warmup and decay
- **Comparative analysis** with CNN models
- **Visualization tools** to understand model behavior

## Results

Our improved Vision Transformer achieves approximately 87% accuracy on the CIFAR-10 test set, outperforming our CNN baseline (84%). This demonstrates that with proper optimization, Vision Transformers can excel even on smaller datasets with limited computational resources.

Key performance metrics:

| Model | Test Accuracy | Training Time |
|-------|---------------|--------------|
| Vision Transformer (ViT) | 87.2% | 45 min |
| Convolutional Neural Network (CNN) | 84.1% | 25 min |

## Project Structure

- `models/` - Trained model files (.h5)
- `images/` - Visualizations and plots
- `notebooks/` - Jupyter notebooks with the implementation
- `src/` - Source code modules
- `inference.py` - Script for making predictions with trained models

## Requirements

The project requires:
- TensorFlow 2.x
- NumPy
- Matplotlib
- scikit-learn
- seaborn

Install all dependencies with:
pip install -r requirements.txt

## Usage

### Training

You can train the models using:
python src/train.py

Or run the Jupyter notebook `notebooks/vision_transformer_cifar10.ipynb`.

### Inference

To make predictions on new images:
python inference.py --image path/to/your/image.jpg --model models/vit_cifar10_model.h5

## Visualizations

![Comparison between ViT and CNN](images/vit_vs_cnn_comparison.png)
![Confusion Matrix](images/vit_confusion_matrix.png)

## Acknowledgements

This project was inspired by the original Vision Transformer paper:
- Dosovitskiy, A., Beyer, L., Kolesnikov, A., Weissenborn, D., Zhai, X., Unterthiner, T., ... & Houlsby, N. (2020). An image is worth 16x16 words: Transformers for image recognition at scale. arXiv preprint arXiv:2010.11929.

## License

MIT
