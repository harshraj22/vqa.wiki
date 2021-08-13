## Stacked Attention Networks for Image Question Answering: [[paper](https://arxiv.org/pdf/1511.02274.pdf)], [[code]()]


### 1. Architectural overview:
##### 1.1 Image Features:
Image features are extracted using a CNN, and the features are arranged to form a `m x h` matrix.
![A3282E37-3636-4209-9C86-DA8BF62D2191_4_5005_c](https://user-images.githubusercontent.com/46635452/129331784-e221bd8f-7923-4298-a9c7-1606e857789a.jpeg)

#### 1.2 Question Features:
Question features are extracted using LSTM, giving a final output vector of shape `h`.

<img src="https://user-images.githubusercontent.com/46635452/129332949-65574cab-1fd3-461c-96fe-bca4f1d05ff6.png" height="300">


### 2. Dataset and training details:

### 3. Our results:

