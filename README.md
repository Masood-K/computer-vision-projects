# Computer Vision: From CNNs to Transformers

I started by implementing convolutional networks for image classification, then explored efficient architectures and transfer learning. From there, I studied self-attention and built a Vision Transformer in PyTorch.

[1. Convolutional networks](#1-convolutional-networks) · [2. Efficient CNNs and transfer learning](#2-efficient-cnns-and-transfer-learning) · [3. Attention and Transformers](#3-attention-and-transformers)

## Repository layout

- [`convolutions/`](convolutions/README.md): CNN implementations, pretrained CNN experiments and transfer learning.
- [`transformers/`](transformers/README.md): self-attention and the Vision Transformer.
- [`flower_images/`](flower_images/): shared flower-classification dataset. General neural-network notebooks and OpenCV are separate from these two tracks.

## 1. Convolutional networks

Start with the flower-classification notebooks. The AlexNet and VGG implementations show how convolution, pooling and the classifier fit together. The pretrained-model notebooks are separate experiments, not from-scratch implementations.

| Start here | What I worked on |
| :--- | :--- |
| [AlexNet-style CNN](convolutions/alexnet/NN_with_alexnet_for_5flowers.ipynb) | Implemented and trained a Keras model for five flower classes. |
| [VGG-style CNN](convolutions/vgg/NN_with_tf_scratch_vgg_for_5flower.ipynb) | Implemented VGG-style convolutional blocks and trained the model in Keras. |
| [GoogLeNet](convolutions/googlenet/) · [ResNet](convolutions/resnet/) · [DenseNet](convolutions/densenet/) | Explored pretrained CNNs for flower classification. |

## 2. Efficient CNNs and transfer learning

- [MobileNet in PyTorch](convolutions/mobilenet/NN_with_pytorch_mobilenet_scratch_for_5flowers.ipynb): implemented depthwise-separable convolutions and trained on five flower classes. [See the pretrained MobileNet experiment](convolutions/mobilenet/NN_with_pytorch_mobilenet_pretrained_for_5flowers.ipynb).
- [SqueezeNet](convolutions/squeezenet/): implemented Fire modules and studied modified architectures and pretrained models.
- [EfficientNet](convolutions/efficientnet/) and [NASNet](convolutions/nasnet/): explored pretrained models.
- [Transfer learning](convolutions/transfer-learning/): experimented with frozen feature extractors, fine-tuning, differential learning rates and learning-rate schedules.

## 3. Attention and Transformers

- [Self-attention in PyTorch](transformers/self-attention/Self_Attention.ipynb): implemented the attention calculation and inspected its outputs on a small example.
- [Vision Transformer on MNIST](transformers/vision-transformer/Coding_ViT_architecture_using_pytorch_MNIST.ipynb): built patch embeddings, Transformer encoder blocks using PyTorch’s multi-head attention, and a classification head. The saved 10-epoch run reports **98.16% accuracy** on MNIST’s test split, which the notebook evaluates after each epoch. This is a notebook result, not a separate final benchmark.

## How to explore

Open the notebooks in Jupyter. Some flower-classification notebooks were written for Colab and point to a Drive path; update those paths to your local `flower_images/` folders. The ViT notebook downloads MNIST through torchvision. Some pretrained-model notebooks also download weights. There is no common benchmark or pinned environment across all notebooks. The notebooks moved without changing their code or saved outputs. [Open the layout before the move](https://github.com/Masood-K/computer-vision-projects/tree/cbf4ba8d527e68300b190b7aed934f971e3a2b44) if you need an old notebook path.

<details>
<summary>Neural network foundations</summary>

[Linear image classifier](Linear_NN_for_images.ipynb) · [Activation functions](NN_with_act_for_images.ipynb) · [Overfitting experiments](NN_with_overfit_tech_for_images.ipynb)

</details>

[Portfolio](https://masood-patan.vercel.app) · [Ground Heat PINNs](https://github.com/Masood-K/Ground_heat_pinns) · [GitHub profile](https://github.com/Masood-K)
