
# TensorRT-Optimized Model on **Ball Detection** (Num Labels=1)

## 2019-10-25
* Configuration
  * frozen_model: frozen_model_0904.tar.gz
  * NVIDIA RTX 2080Ti
  * 300x300 input image 
* Result Table

  | Name | Try 1 Avg (msec) | Try 1 Std (msec) | Try 2 Avg (msec) | Try 2 Std (msec) |
  | ---| --- | --- | --- | --- |
  | Native |  4.0909 | 0.2130 | 4.8502 | 0.1176 | 
  | FP32   |  3.7312 | 0.0684 | 3.7657 | 0.0771 |
  | FP16   |  3.1881 | 0.0773 | 3.1875 | 0.0737 |
  | INT8   |  3.0779 | 0.0718 | 2.9412 | 0.1227 |

# Version
| Type | Ubuntu | Cuda | Tensorflow | TensorRT | INT8 (ms) | FP16 (ms) |
| --- | --- | --- | --- | --- | --- | --- |
| docker nvcr.io/nvidia/tensorflow:19.06-py3 | 16.04 | 10.1 | 1.13.1 | 5.1.5 | 2.3 | 2.7 |
| docker nvcr.io/nvidia/tensorflow:19.08-py3 | 18.04 | 10.1 | 1.14.0 | 5.1.5 | 2.7 | 3.0 |
| Native | 18.04 | 10.0 | 1.13.1 | 5.1.5 | 2.3 | 2.7 |
| Native | 18.04 | 10.0 | 1.14.0 | 5.1.5 | Run Failed | Run Failed |
