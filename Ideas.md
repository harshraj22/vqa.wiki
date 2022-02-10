Source: [gist](https://gist.github.com/harshraj22/cc64a15c658f964f588ff5c13bacbcde)

* [1x1 convolutions](https://arxiv.org/abs/1312.4400) have been extensively used to reduce the number of parameters without affecting the results much
* Deep Mutual Learning: Unlike bagging/ boosting, models learn jointly, and help each other to fit well
* Skip connections: Help solving `degradation problem` without adding parameters.
* `Hard Sample Mining`

List of some fusion techniques [This could help as we will have to fuse two branches i.e image and text.]

1. https://arxiv.org/pdf/2003.10758.pdf
1. https://arxiv.org/pdf/2103.09422v1.pdf
1. http://www.zhengzhu.net/upload/P6938bc861e8d4583bf47d47d64ed9598.pdf
1. concatenation
1. convolution

Space Efficient tensor operations:
1. https://arxiv.org/pdf/1901.11261.pdf

* [Weak supervised Learning](https://youtu.be/SS9fvo8mR9Y?t=893)


1. There exist better evaluation metrics than rule based ones (BLEU, CIDER) as @akhileshkb was mentioning. [reference](https://arxiv.org/pdf/2008.12009.pdf)
1. Loss functions similar to classification problem might not be the best idea. Rather exploration of loss function which takes into account the meaning of words might be helpful.

<hr>

* [Knowledge distillation](https://arxiv.org/abs/2006.05525) for building small models (small num of parameters) with high performance.            
* Intermediate feedback: Introduce a loss function for middle layers of CNN, generate ground truth by some existing rule based methods (eg edge detectors).

* domain divergence and zero-shot probing
* ~Generate captions using a captioning model, and use the captions, with the question to generate the answers.~ [here](https://arxiv.org/pdf/2106.13445v1.pdf)
* Network Pruning
* multi-plateau ensemble of FPN (Feature Pyramid Network)
* smart circle crop technique
* progressive learning
* Continual Learning
* Weight Normalization
* Pseudo-labeling

<hr>

Interesting Dataset  
* CLEVER (https://cs.stanford.edu/people/jcjohns/clevr/)  
a simpler synthetic dataset made of sphere, cube and cone.  
We can may be start with this and move forward.

<hr>
Weight Normalization:  <a href="https://proceedings.neurips.cc/paper/2016/file/ed265bc903a5a097f61d3ec064d96d2e-Paper.pdf#:~:text=We%20present%20weight%20normalization%3A%20a%20reparameterization%20of%20the,we%20speed%20up%20convergence%20of%20stochastic%20gradient%20descent" > paper </a>

* [Image text retrival](https://arxiv.org/abs/2001.07966)

<hr>
<br>

- Bayesian Deep Learning <br>                        
- Meta Learning <br>     
- [Self supervised Deep Learning](https://medium.com/sharechat-techbyte/video-content-moderation-using-semi-supervised-learning-with-few-labeled-examples-94d9a7f2c05b) <br>    
- Sparse matrices <br>    
- [Bayesian optimisation and Reinforcement Learning](https://ece.iisc.ac.in/~sayak/documents/google_poster.pdf)
- Geomtric Deep Learning
- 3D Computer Vision

- [SinGan](https://github.com/tamarott/SinGAN)

<hr>

- Fedrated Learning