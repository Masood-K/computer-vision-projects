# Convolutional networks

This is the first track in [Computer Vision: From CNNs to Transformers](../README.md).

- **CNN foundations:** [AlexNet](alexnet/) and [VGG](vgg/).
- **Pretrained CNN experiments:** [GoogLeNet](googlenet/), [ResNet](resnet/) and [DenseNet](densenet/).
- **Efficient architectures:** [MobileNet](mobilenet/), [SqueezeNet](squeezenet/), [EfficientNet](efficientnet/) and [NASNet](nasnet/).
- **[Transfer learning](transfer-learning/):** frozen feature extractors, fine-tuning and learning-rate experiments.

## Run a notebook

1. Follow the [Jupyter and dependency setup](../README.md#how-to-explore) and use the frameworks imported by your chosen notebook.
2. Keep the [shared dataset](../flower_images/) at the repository root, with class folders under both `train/` and `val/`. The formerly Colab-only notebooks now find it automatically from your working directory or a parent directory. To use a different copy, set `FLOWER_DATA_ROOT` to the directory containing both splits before launching the kernel, or assign it in Python before running the first cell.
3. In older notebooks with a hard-coded Windows path, point the train and validation paths to those same folders before running. Pretrained notebooks can require an internet connection to download weights.

The path update did not retrain the networks or change evaluation code. In particular, the two scratch SqueezeNet notebooks use the training transform for validation, so random augmentation can affect those validation results.

Next: [Self-attention and Transformers](../transformers/README.md).
