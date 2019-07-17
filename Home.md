Welcome to the tensorrt_tutorials wiki!
## Install
* Download [link](https://drive.google.com/file/d/1i6zDpkMPjrwVwmMErAR6k0zrM_4teACP/view?usp=sharing)
* `tree -d`
```
./nvidia_tftrt_dli_resource/
├── ball_models
│   ├── frozen_model
│   │   └── saved_model
│   │       └── variables
│   ├── optimized_model_FP16
│   ├── optimized_model_FP32
│   ├── optimized_model_INT8
│   ├── saved_model
│   │   └── variables
│   ├── test_data
│   ├── test_result
│   ├── test_result_FP16
│   ├── test_result_FP32
│   └── test_result_INT8
```
## References
* nvidia DLI
  * https://courses.nvidia.com/courses/course-v1:DLI+L-FX-18+V1/about
* TensorRT Optimization for Object Detection by SKT
  * https://devblogs.nvidia.com/large-scale-object-detection-tensorrt/
* Basics of TensorRT-Tensorflow
  * https://devblogs.nvidia.com/tensorrt-integration-speeds-tensorflow-inference/
* Deploying
  * https://devblogs.nvidia.com/deploying-deep-learning-nvidia-tensorrt/