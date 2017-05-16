# Welcome to the caffe wiki!
## tips :100: 
### +Driver
### +CUDA
    6.1.1. Environment Setup
The PATH variable needs to include /usr/local/cuda-8.0.61/bin
To add this path to the PATH variable:
$ export PATH=/usr/local/cuda-8.0.61/bin${PATH:+:${PATH}}
In addition, when using the runfile installation method, the LD_LIBRARY_PATH variable needs to contain /usr/local/cuda-8.0.61/lib64 on a 64-bit system, or /usr/local/cuda-8.0.61/lib on a 32-bit system
To change the environment variables for 64-bit operating systems:
$ export LD_LIBRARY_PATH=/usr/local/cuda-8.0.61/lib64\
                         ${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
Read more at: http://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html#ixzz4hE7FjCCY 
Error : /usr/bin/ld: cannot find -lnvcuvid 
ANswer :
A lazy fix would be to run (for cuda 8.0):

find . -type f -execdir sed -i 's/UBUNTU_PKG_NAME = "nvidia-367"/UBUNTU_PKG_NAME = "nvidia-375"/g' '{}' \;

in ~/NVIDIA_CUDA-8.0_Samples/.
Answer : 
### +CUDNN
### +Caffe
