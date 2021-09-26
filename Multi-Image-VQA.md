### Architectural details:
- Used vgg19 as a feature extractor for image, and LSTM for question.
- Vocab size is the default one provided by Bert.
- Used Bert tokenizer.
![image](https://user-images.githubusercontent.com/46635452/132516762-1047b3ea-6496-4eb7-96aa-0dd14e8fc80e.png)

![image](https://user-images.githubusercontent.com/46635452/132751477-a145fad9-044d-40dc-9f02-56aae87c08dc.png)



### Dataset details:
- Dataset is created using ground truth from CLEVER dataset, and additional images are taken from Tiny-Imagenet dataset.
- The index of ground truth image is changed for each data point.


### Training & Results:
- Used ReduceOnPlatue learning rate scheduler with patience 6.
- total loss = `word classification loss + lambda * image classification loss`, with current lambda value 100.
![LossGraph](https://user-images.githubusercontent.com/46635452/132392846-f1873d14-05cc-410a-acb6-ce461680e0db.png)


### Results
|sr. No | Model | Dataset (Num data points) | Image Accuracy | word Accuracy | epochs |
|-------|-------|---------|----------------|---------------|--------|
| 1     | vgg + Attention + Trainable embedding (~2500) | Textvqa + CLEVER | 90    | 32  | 90 |
| 2.    | vgg + Attention + Trainable embedding (~2500) | VQA2.0 + Caltech256 | 61 | 19  | 90 |