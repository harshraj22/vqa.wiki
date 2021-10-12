![](https://imgr.search.brave.com/RWm__vUsB2hLjm2bCnCwmIRHs3b0dYCRfdQ2GR0gIfA/fit/1200/1006/ce/1/aHR0cHM6Ly9yYXcu/Z2l0aHVidXNlcmNv/bnRlbnQuY29tL2tl/eGlueWkvbnMtdnFh/L21hc3Rlci9pbWcv/bW9kZWwucG5n)

training data: 270 program annotations and 4K images.  
accuracy: 99.8%  

  
Current leading approaches are
based on neural attentions [Yang et al., 2016, Lu et al., 2016], which draw inspiration from human
perception and learn to attend the visual components that serve as informative evidence to the
question.  
  
1. Scene parser (material, color, shape, size, x, y, z)  
2. question parser
3. program executor  


Expaining:  
CLEVER has automatic question generator. So, they have some grammer and stuff. This paper tries to represent the question sentence as programe.   
images, they first get the mask then run rcnn and get [shape, color, material, size, x, y ,z ] ... doable right. Not very tough for neural network to learn this.  7x1 is the feature size from image.  

Then they execute the question program on image features.  Done that's it. So, this can't be used for any general images. Very specific datasets like CLEVER, minecrafts wud work.

