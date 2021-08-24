# Towards VQA Models That Can Read [[Paper](https://arxiv.org/pdf/1904.08920v2.pdf)]

## Architectural Overview

Logic here is 

```
t = recognize text from image using OCR  
p = probabilities of the answers for pre-defined answer vocabulary of fixed side.

r = 1 (if the answer is to be given from given text) 0 (if the answer is to be given from image)

if r == 1: 
    directly copy the OCR recognised text
else:
    return the max probability word from answer vocabulary.
```

Now, r is determined using MLPs input to which is concate(glove(question), VQA_features).     
VQA_Features = attention on LSTM embedding of GLove output of question and image features. (regions or grid, can be experimented. They are open to this) 

## Dataset 
TextVQA 

## Our Result
We didn't try.

