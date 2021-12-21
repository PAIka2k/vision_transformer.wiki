**AN IMAGE IS WORTH 16X16 WORDS: TRANSFORMERS FOR IMAGE RECOGNITION AT SCALE**

## Abstract

While the Transformer architecture has become the de-facto standard for natural language processing tasks, its applications to computer vision remain limited.
> 자연어 처리파트에서는 트랜스포머 구조가 사실상 표준이 되었지만, 컴퓨저 비전 파트에의 적용은 아직 제한적이다.

In vision, attention is either applied in conjunction with convolutional networks, or used to replace certain components of convolutional networks while keeping their overall structure in place.
> 비전 파트에서 어텐션은 CNN 네트워크와 결합해서 사용이 되거나 가존의 전체적인 CNN 구조는 유지하며 구조의 일부분만 대체하는 방향으로 사용되어 왔다.

We show that this reliance on CNNs is not necessary and a pure transformer applied directly to sequences of image patches can perform very well on image classification tasks.
> CNN에 대한 의존은 필수적인게 아니며 이미지 분류 문제에서 이미지 패치의 시퀀스를 바로 적용한 순수 트랜스포머 구조만으로 매우 좋은 성능을 보이는 것을 확인할 수 있었다.

When pre-trained on large amounts of data and transferred to multiple mid-sized or small image recognition benchmarks (ImageNet, CIFAR-100, VTAB, etc.), Vision Transformer (ViT) attains excellent results compared to state-of-the-art convolutional networks while requiring substantially fewer computational resources to train.
> 굉장히 많은 양의 데이터에 의해 pre train 된 모델을 ImageNet, CIFAR-100과 같은 적당한 크기의 데이터셋에 적용했을 때, Vision Transformer(ViT)는 SOTA CNN 네트워크와 비교했을 때 학습을 위한 계산적 자원은 적게 사용하며 더 좋은 결과를 얻었다.