![](https://github.com/harshraj22/vqa/blob/main/2.png)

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

