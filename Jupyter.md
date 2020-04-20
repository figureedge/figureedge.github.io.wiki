## Jupyter notebook and iPython

Run ```jupyter kernelspec list``` to get the paths of all your kernels.

Non-defsult kernel will be initiated in ```/AppData/```

Default kernel is under ```/Anaconda3/``` if the kernel is installed by Anaconda3

```
(tf-gpu-1.15) C:\Users\T7920\Downloads>jupyter kernelspec list
Available kernels:
  python37464bitbaseconda01a4296821204c73b18e685cb830134e     C:\Users\T7920\AppData\Roaming\jupyter\kernels\python37464bitbaseconda01a4296821204c73b18e685cb830134e
  python37764bittfgpuconda00f52c52540e4ab8b11c47c0d5150eaa    C:\Users\T7920\AppData\Roaming\jupyter\kernels\python37764bittfgpuconda00f52c52540e4ab8b11c47c0d5150eaa
  python3                                                     C:\Users\T7920\Anaconda3\envs\tf-gpu-1.15\share\jupyter\kernels\python3
```

Then simply uninstall your unwanted-kernel by ```jupyter kernelspec uninstall unwanted-kernel```

The kernel list will not be removed after uninstall the env. in Anaconda3 but can not be initiated. 

To avoid confusion, manually remove the kernel with jupyter command.  

