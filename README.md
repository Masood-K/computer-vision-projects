# Computer Vision: From CNNs to Transformers

I started by building an **AlexNet-style CNN** for flower classification, then explored efficient convolutions, transfer learning, and self-attention. This repository follows that progression up to a Vision Transformer in PyTorch.

![From CNNs to Transformers: the AlexNet-style notebook passes RGB flower images through convolutions and pooling into five class predictions; the Vision Transformer splits digit images into patches and uses self-attention to predict one of ten digits.](assets/from-cnn-to-transformer.svg)

[Start with AlexNet](#1-alexnet-learn-the-cnn-basics) · [See the MobileNet experiment](#2-mobilenet-make-the-cnn-lighter) · [Continue to the Vision Transformer](#3-vision-transformer-learn-attention)

## 1. AlexNet: Learn the CNN basics

**Keras · Five flower classes.** I implemented an AlexNet-style network with five convolutional layers, pooling, and a dense classifier. I used this notebook to understand how features build up from pixels to a class prediction.

[Open the AlexNet implementation](convolutions/alexnet/NN_with_alexnet_for_5flowers.ipynb) · [See the VGG follow-up](convolutions/vgg/NN_with_tf_scratch_vgg_for_5flower.ipynb)

## 2. MobileNet: Make the CNN lighter

**PyTorch · Five flower classes.** I implemented depthwise-separable convolutions, which filter each channel separately before a pointwise convolution combines the channels. The saved run peaked at **78.9% validation accuracy** at epoch 9.

![MobileNet notebook output: training and validation accuracy across ten epochs on five flower classes.](assets/mobilenet-flower-accuracy.png)

[Open the MobileNet implementation](convolutions/mobilenet/NN_with_pytorch_mobilenet_scratch_for_5flowers.ipynb) · [Browse the CNN track](convolutions/README.md)

## 3. Vision Transformer: Learn attention

**PyTorch · MNIST handwritten digits.** I split each digit into 16 patches and built a classifier using patch embeddings, positional embeddings, and Transformer blocks. The saved run reports **98.16% on MNIST’s test split** after ten epochs. The notebook evaluates on that split every epoch, so this is not an independent final benchmark.

![Vision Transformer notebook output: training and evaluation accuracy across ten epochs on MNIST.](assets/vit-mnist-accuracy.png)

[Open the self-attention notebook](transformers/self-attention/Self_Attention.ipynb) · [Open the ViT implementation](transformers/vision-transformer/Coding_ViT_architecture_using_pytorch_MNIST.ipynb)

*These are saved results from different datasets, not a head-to-head comparison of MobileNet and ViT.*

## Browse all experiments

[Convolutional networks](convolutions/README.md) · [Attention and Transformers](transformers/README.md) · [Shared flower dataset](flower_images/)

<details>
<summary>Full notebook index</summary>

### 1. Convolutional networks

Start with the flower-classification notebooks. The AlexNet and VGG implementations show how convolution, pooling and the classifier fit together. The pretrained-model notebooks are separate experiments, not from-scratch implementations.

| Start here | What I worked on |
| :--- | :--- |
| [AlexNet-style CNN](convolutions/alexnet/NN_with_alexnet_for_5flowers.ipynb) | Implemented and trained a Keras model for five flower classes. |
| [VGG-style CNN](convolutions/vgg/NN_with_tf_scratch_vgg_for_5flower.ipynb) | Implemented VGG-style convolutional blocks and trained the model in Keras. |
| [GoogLeNet](convolutions/googlenet/) · [ResNet](convolutions/resnet/) · [DenseNet](convolutions/densenet/) | Explored pretrained CNNs for flower classification. |

### 2. Efficient CNNs and transfer learning

- [MobileNet in PyTorch](convolutions/mobilenet/NN_with_pytorch_mobilenet_scratch_for_5flowers.ipynb): implemented depthwise-separable convolutions and trained on five flower classes. [See the pretrained MobileNet experiment](convolutions/mobilenet/NN_with_pytorch_mobilenet_pretrained_for_5flowers.ipynb).
- [SqueezeNet](convolutions/squeezenet/): implemented Fire modules and studied modified architectures and pretrained models.
- [EfficientNet](convolutions/efficientnet/) and [NASNet](convolutions/nasnet/): explored pretrained models.
- [Transfer learning](convolutions/transfer-learning/): experimented with frozen feature extractors, fine-tuning, differential learning rates and learning-rate schedules.

### 3. Attention and Transformers

- [Self-attention in PyTorch](transformers/self-attention/Self_Attention.ipynb): implemented the attention calculation and inspected its outputs on a small example.
- [Vision Transformer on MNIST](transformers/vision-transformer/Coding_ViT_architecture_using_pytorch_MNIST.ipynb): built patch embeddings, Transformer encoder blocks using PyTorch’s multi-head attention, and a classification head. The saved 10-epoch run reports **98.16% accuracy** on MNIST’s test split, which the notebook evaluates after each epoch. This is a notebook result, not a separate final benchmark.


</details>

## How to explore

Install JupyterLab in an isolated Python environment and launch it from the checkout root:
```bash
python -m pip install jupyterlab matplotlib
python -m jupyter lab
```

Install the framework used by the notebook you open: `python -m pip install torch torchvision` for PyTorch notebooks (choose compatible builds for your CPU/GPU), or `python -m pip install tensorflow` for TensorFlow/Keras notebooks. Start with a fresh kernel and run cells in order. See [CNN setup and dataset paths](convolutions/README.md#run-a-notebook). The ViT notebook downloads MNIST through torchvision, and pretrained-model notebooks may need network access for weights.

The outputs and plots are historical and remain unchanged. Notebook environments are not pinned or uniformly retested, and the saved results are not a common benchmark. [Original file layout](https://github.com/Masood-K/computer-vision-projects/tree/cbf4ba8d527e68300b190b7aed934f971e3a2b44).

<details>
<summary>Neural network foundations</summary>

[Linear image classifier](Linear_NN_for_images.ipynb) · [Activation functions](NN_with_act_for_images.ipynb) · [Overfitting experiments](NN_with_overfit_tech_for_images.ipynb)

</details>

[Portfolio](https://masood-patan.vercel.app) · [Ground Heat PINNs](https://github.com/Masood-K/Ground_heat_pinns) · [GitHub profile](https://github.com/Masood-K)
