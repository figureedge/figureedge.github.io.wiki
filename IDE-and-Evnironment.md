




## Machine learning frameworks 

### PyTorch
Actually, PyTorch does not need cuda toolkit, it already contains everything in the package.
```
conda install pytorch torchvision cudatoolkit=10.1 -c pytorch
```

### TensorFlow 
To install the current release of CPU-only TensorFlow, recommended for beginners:
```
conda create -n tf tensorflow
conda activate tf
```

Or, to install the current release of GPU TensorFlow on Linux or Windows:
```
conda create -n tf-gpu tensorflow-gpu
conda activate tf-gpu
```

Or
```
conda install -c anaconda tensorflow-gpu
```

Or
```
conda install tensorflow-gpu
```

## Python packages 
numpy install for example 

### pip
```
pip install numpy
```
### conda
```
conda install numpy
```
```
conda install -c anaconda numpy
```

### Some suggested packages
* PASS NumPy installed
* PASS SciPy installed
* PASS matplotlib installed
* PASS PyTorch installed
* PASS tqdm installed

