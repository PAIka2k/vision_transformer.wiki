# Vision Transformer

## 1. Introduction

Self-attention-based architectures, in particular Transformers (Vaswani et al., 2017), have become the model of choice in natural language processing (NLP).
> Transformers와 같은 Self-attention 기반의 모델들은 자연어 처리에서 굉장히 많이 사용되고 있다.

The dominant approach is to pre-train on a large text corpus and then fine-tune on a smaller task-specific dataset (Devlin et al., 2019).
> 가장 많이 사용되는 접근법은 큰 데이터셋에 사전 학습을 진행하고 특정 데이터셋에 fine-tuning하는 방식이다.

Thanks to Transformers’ computational efficiency and scalability, it has become possible to train models of unprecedented size, with over 100B parameters.
> Transformers의 계산 효율성과 확장성 덕분에, 1000억개의 parameter 이상의 모델을 학습하는 것도 가능하다.

With the models and datasets growing, there is still no sign of saturating performance.
> 모델과 데이터셋이 점점 커지더라도, 성능은 여전히 좋다.
---
In computer vision, however, convolutional architectures remain dominant. Inspired by NLP successes, multiple works try combining CNN-like architectures with self-attention, some replacing the convolutions entirely.
> 그러나 컴퓨터 비전파트에서는 여전히 CNN 구조가 지배적이다. 자연어 처리에서의 성공에서 영감을 받아 self-attention을 CNN 구조와 결합하거나 convolution 전체를 교체하려는 많은 연구들이 있었다.

The latter models, while theoretically efficient, have not yet been scaled effectively on modern hardware accelerators due to the use of specialized attention patterns.
> 후자의 경우 이론적으로는 효율적이지만, specialized attention pattern들을 사용하기 때문에 현대의 하드웨어에 효율적으로 적용되지 않는다.

Therefore, in large-scale image recognition, classic ResNet-like architectures are still state of the art.
> 위와 같은 이유로, 큰 크기의 이미지 인식에서 여전히 ResNet 기반의 구조들이 SOTA를 기록하고 있다.
---
Inspired by the Transformer scaling successes in NLP, we experiment with applying a standard Transformer directly to images, with the fewest possible modifications.
> 자연어처리의 Transformer scaling 성공으로부터 영감을 받아, 최소한의 수정만하며 이미지에 트랜스포머 모델을 적용했다.

To do so, we split an image into patches and provide the sequence of linear embeddings of these patches as an input to a Transformer.
> 이미지를 패치들로 나누고 패치들에 linear embedding을 먹여 이를 트랜스포머의 입력값으로 사용했다.

Image patches are treated the same way as tokens (words) in an NLP application. We train the model on image classification in supervised fashion.
> 이미지 패치들은 자연어에서의 토큰과 같이 다뤄졌다. 지도학습방식으로 이미지 분류를 위한 모델을 학습시켰다.
---
When trained on mid-sized datasets such as ImageNet without strong regularization, these models yield modest accuracies of a few percentage points below ResNets of comparable size.
> 강력한 regularization 없이 ImageNet과 같은 적당한 크기의 데이터셋에 학습했을때, 비슷한 크기의 ResNet모델과 비교해서 좋지 않은 결과를 얻었다.

This seemingly discouraging outcome may be expected: Transformers lack some of the inductive biases inherent to CNNs, such as translation equivariance and locality, and therefore do not generalize well when trained on insufficient amounts of data.
> 이러한 결과로 다음을 기대할 수 있다 : 트랜스포머는 CNN에 내재되어있는 _translation equivariance(input 위치 달라져도 output 동일) and locality_ 와 같은 inductive biases들이 부족하다. 그러므로 충분하지 않은 양의 데이터에 대해 학습을 시켰을때 generalize를 잘 하지 못한다.
---
However, the picture changes if the models are trained on larger datasets (14M-300M images). We find that large scale training trumps inductive bias.
> 그러나 만약 모델이 큰 데이터셋(14M~300M)에서 학습된다면 얘기는 달라진다. 더 큰 데이터셋이 inductive bias보다 더 큰 영향을 끼치는 걸 확인했다.

Our Vision Transformer (ViT) attains excellent results when pre-trained at sufficient scale and transferred to tasks with fewer datapoints.
> ViT는 충분한 크기의 데이터셋에서 사전학습 된 후 다른 데이터셋에 적용될 때 훌륭한 결과를 보인다.