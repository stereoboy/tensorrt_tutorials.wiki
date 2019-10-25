
# TensorRT-Optimized Model on **Ball Detection** (Num Labels=1)

## 2019-10-25
* Configuration
  * frozen_model: frozen_model_0904.tar.gz
  * name: GeForce RTX 2080 Ti major: 7 minor: 5 memoryClockRate(GHz): 1.545
  * 300x300 input image 
* Result Table

  | Name | Try 1 Avg (msec) | Try 1 Std (msec) | Try 2 Avg (msec) | Try 2 Std (msec) |
  | ---| --- | --- | --- | --- |
  | Native |  4.0909 | 0.2130 | 4.8502 | 0.1176 | 
  | FP32   |  3.7312 | 0.0684 | 3.7657 | 0.0771 |
  | FP16   |  3.1881 | 0.0773 | 3.1875 | 0.0737 |
  | INT8   |  3.0779 | 0.0718 | 2.9412 | 0.1227 |

* Configuration
  * frozen_model: frozen_model_0904.tar.gz
  * name: Xavier major: 7 minor: 2 memoryClockRate(GHz): 1.5
  * 300x300 input image 
* Result Table

  |  Name  |  Mean (ms) |  Std (ms)  |
  |  ----  |  --------- |  --------  |
  | Natv#0 | 41.7748     | 6.9097     |
  | Natv#1 | 42.2743     | 12.7793     |
  | FP32#0 | 30.3251     | 8.4833     |
  | FP32#1 | 27.0842     | 2.5444     |
  | FP16#0 | 27.9237     | 1.8271     |
  | FP16#1 | 27.2860     | 4.5252     |
  | INT8#0 | 19.4189     | 3.4396     |
  | INT8#1 | 18.7908     | 2.2428     |


# Version
| Type | Ubuntu | Cuda | Tensorflow | TensorRT | INT8 (ms) | FP16 (ms) |
| --- | --- | --- | --- | --- | --- | --- |
| docker nvcr.io/nvidia/tensorflow:19.06-py3 | 16.04 | 10.1 | 1.13.1 | 5.1.5 | 2.3 | 2.7 |
| docker nvcr.io/nvidia/tensorflow:19.08-py3 | 18.04 | 10.1 | 1.14.0 | 5.1.5 | 2.7 | 3.0 |
| Native | 18.04 | 10.0 | 1.13.1 | 5.1.5 | 2.3 | 2.7 |
| Native | 18.04 | 10.0 | 1.14.0 | 5.1.5 | Run Failed | Run Failed |
