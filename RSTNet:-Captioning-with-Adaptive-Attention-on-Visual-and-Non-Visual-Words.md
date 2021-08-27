## RSTNet: Captioning with Adaptive Attention on Visual and Non-Visual Words [[paper](https://openaccess.thecvf.com/content/CVPR2021/papers/Zhang_RSTNet_Captioning_With_Adaptive_Attention_on_Visual_and_Non-Visual_Words_CVPR_2021_paper.pdf)][[code](https://github.com/zhangxuying1004/RSTNet)]

###### Submitted: _CVPR 2021_

### 1. Architectural overview:
They show using grid features from as their visual representation instead of popularly used region features from bottom up attention improves performance.
> ##### 1.1 Grid Augmented Module:
> ![image](https://user-images.githubusercontent.com/46635452/130344939-240fd5f4-fdca-4e78-b503-23121672142d.png)

> On flattening the feature maps (h, w, d) from the image features extractors, the spatial representation of grids is lost. This module is intended to help capturing the spatial representation.
>  They calculate Relative Geometric Relationships between grids λ<sub>g</sub> ∈ R <sup>N×N</sup>, where N = hxw, which is essentially giving indexes to each cell, and passing that index vector through a fully connected layer (nn.Linear) followed by ReLU activation.
```python

# https://github.com/zhangxuying1004/RSTNet/blob/cfec0b296a7ddbe0a4a820d9c2a656fb1a1ee96c/models/rstnet/grid_aug.py#L49
def get_relative_pos(x, batch_size, norm_len):
    x = x.view(1, -1, 1).expand(batch_size, -1, -1)
    return  x / norm_len


def get_grids_pos(batch_size, seq_len, grid_size=(7, 7)):
    assert seq_len == grid_size[0] * grid_size[1]

    # record the pos of each grid according to the form of region box
    x = torch.arange(0, grid_size[0]).float().cuda()
    y = torch.arange(0, grid_size[1]).float().cuda()

    px_min = x.view(-1, 1).expand(-1, grid_size[0]).contiguous().view(-1)
    py_min = y.view(1, -1).expand(grid_size[1], -1).contiguous().view(-1)

    px_max = px_min + 1
    py_max = py_min + 1

    # scale pos
    rpx_min = get_relative_pos(px_min, batch_size, grid_size[0])
    rpy_min = get_relative_pos(py_min, batch_size, grid_size[1])

    rpx_max = get_relative_pos(px_max, batch_size, grid_size[0])
    rpy_max = get_relative_pos(py_max, batch_size, grid_size[1])

    return rpx_min, rpy_min, rpx_max, rpy_max
    # shapes: torch.Size([1, 49, 1]), torch.Size([1, 49, 1]), torch.Size([1, 49, 1]), torch.Size([1, 49, 1])


print([x.item() for x in (rpx_max * 7)[0]])       
>>> [1.0, 1.0, 1.0, 1.0, 1.0, 1.0, 1.0, 
2.0, 2.0, 2.0, 2.0, 2.0, 2.0, 2.0, 
3.000000238418579, 3.000000238418579, 3.000000238418579, 3.000000238418579, 3.000000238418579, 3.000000238418579, 3.000000238418579, 
4.0, 4.0, 4.0, 4.0, 4.0, 4.0, 4.0, 
5.0, 5.0, 5.0, 5.0, 5.0, 5.0, 5.0, 
6.000000476837158, 6.000000476837158, 6.000000476837158, 6.000000476837158, 6.000000476837158, 6.000000476837158, 6.000000476837158, 
7.0, 7.0, 7.0, 7.0, 7.0, 7.0, 7.0]

```

> This indexed positional encoding is used while calculating the attention. Equation 12 gets modified to equation 14       
<img src="https://user-images.githubusercontent.com/46635452/130344839-ccb0984b-3247-45a9-a944-fc8d9d8916e8.png" height="50" ></img>        
<img src="https://user-images.githubusercontent.com/46635452/130344875-8233c88b-ed63-49df-a029-7998b89e8622.png" height="50" ></img> 

> ##### 1.2 Adaptive Attention Module:
> The motivation behind this module is that not all generated words have to have strong correspondence with the visual features of image. For example, the word `with` in the generated caption of the given image is considered a non-visual word, compared to the word `man` (a visual word). The the context of sentence is more important for generating the non visual words, compared to the case of generating a visual word, where image features play a key role.

> <img src="https://user-images.githubusercontent.com/46635452/130345323-a3e576c5-5073-4fcf-8f17-69744c9638bc.png" height="150" alt="Image from RSTNet Paper" ></img> 

> Instead of predicting word using the hidden state h<sub>t</sub> directly,language signals and, visual signals output by encoder and the hidden states are combined together to measure the contribution of visual signals and language signal for each word prediction


### 2. Dataset and training details:
The authors optimize non-differentiable CIDER score directly using [Self Critical Sequence Training](https://arxiv.org/abs/1612.00563)
### 3. Our results: