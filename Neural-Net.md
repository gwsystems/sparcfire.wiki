
## Computer Vision
Testing of various CV techniques.
### Fastai
About 50 to 60% inference accuracy upon initial testing using resnet-34 with
6 categories: plastic, metal, cardboard, paper, glass, and trash.
### OpenCV
Use image segmentation to determine shape and surface area. Might be able to
make depth calculations.
### Tensorflow/Tensorflow Lite

## Machine Learning Frameworks

## Fastai
Based off Pytorch.

## Tensorflow (Lite)
[Tensorflow for poets](https://codelabs.developers.google.com/codelabs/tensorflow-for-poets/#0)

## Neural Net Architectures
There are many neural networks architecture. Each implement different techniques and configurations.
Generally, the more layers the network has, the more accurate it becomes, but it requires more
computation power, such as GPUs. Once the model is trained, inference is done on either using cpu, gpu, or tpu (tensor processing unit).

Finding the best architecture for this project takes some trial and error. It needs to be lightweight,
fast, low power, and accurate.

### Resnet34
The first architecture I tested. It classifies images into glass, plastic, metal, paper, cardboard, and trash.
Initial testing accuracy of 50-60% with an inference time of ~2 seconds.

### MobileNetv2
A neural network designed to be deployed on devices with low computing power (cell phones, tablets, etc).

### Other architectures
- Detectron2
- [Inception v2](https://towardsdatascience.com/a-simple-guide-to-the-versions-of-the-inception-network-7fc52b863202)
- [DeepLabv3](https://github.com/tensorflow/models/tree/master/research/deeplab), semantic segmentation
- YOLOv3
## scr
Each identification technique has its own subdirectory and python virtual environment
- edge: contains py files for image segmentation
- fastai: contains py files for inference and classification



### Datasets
- [coco](https://cocodataset.org/#home)