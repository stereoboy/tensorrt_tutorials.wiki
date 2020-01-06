## Contents
* [2019-09-26](https://github.com/stereoboy/tensorrt_tutorials/wiki/Performance-Verification-by-Version#2019-09-26)
## 2019-09-26
| Type | Ubuntu | Cuda | Tensorflow | TensorRT | INT8 (ms) | FP16 (ms) |
| --- | --- | --- | --- | --- | --- | --- |
| docker nvcr.io/nvidia/tensorflow:19.06-py3 | 16.04 | 10.1 | 1.13.1 | 5.1.5 | 2.3 | 2.7 |
| docker nvcr.io/nvidia/tensorflow:19.08-py3 | 18.04 | 10.1 | 1.14.0 | 5.1.5 | 2.7 | 3.0 |
| Native | 18.04 | 10.0 | 1.13.1 | 5.1.5 | 2.3 | 2.7 |
| Native | 18.04 | 10.0 | 1.14.0 | 5.1.5 | Run Failed | Run Failed |
