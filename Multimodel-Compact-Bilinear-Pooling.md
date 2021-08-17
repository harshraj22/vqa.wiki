# Multimodel Compact Bilinear Pooling

## Architectural overview
- CNN for image and LSTMs for Text modality
- Novel way(explained below) to combine two modalities
- skip connection from text 

### Compact Bilinear Pooling  
Theorem1: counter sketch of the outer product is equal to the convolution of counter sketches.  
Theorem2: Convolution of two tensors is equal to dot product of FFT.  

### Algorithm(to perform outer product of A and B)
1. take counter sketch of A and B.
2. do FFT on both the counter sketches
3. take dot product of both FFT 
4. take FFTI(inverse of FFT) of final tensor.

## Dataset
VQA Dataset (Antol and others) the one from MSCOCO
## Our results 
None
