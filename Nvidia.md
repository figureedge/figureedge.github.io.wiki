## Nvidia cuda toolkit
Stick to 10.1 cuda and 10.2 not test yet. 
* cuda_10.1.243_win10_network

Move on to 10.2
* 442.50-quadro-desktop-notebook-win10-64bit-international-whql
* 442.74-quadro-desktop-notebook-win10-64bit-international-whql
* 442.92-quadro-desktop-notebook-win10-64bit-international-whql

* cuda_10.2.89_441.22_win10
* cudnn-10.2-windows10-x64-v7.6.5.32
* TensorRT-7.0.0.11.Windows10.x86_64.cuda-10.2.cudnn7.6

## Setup

Setup and deployment are two things. If the GPU usage is low even when increasing the batch size then probably cuda toolkits, drivers and TensorRT are not properly installed. 

```
tensorboard               2.1.0                     py3_0
tensorflow                2.1.0           gpu_py37h7db9008_0
tensorflow-base           2.1.0           gpu_py37h55f5790_0
tensorflow-datasets       1.2.0                    py37_0
tensorflow-estimator      2.1.0              pyhd54b08b_0
tensorflow-gpu            2.1.0                h0d30ee6_0
tensorflow-metadata       0.14.0             pyhe6710b0_1
```