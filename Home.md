Welcome to the tensorrt_tutorials wiki!
## nvidia_tftrt_dli_resource
### Install
* Download and extract [base trained data & label data](https://github.com/stereoboy/tensorrt_tutorials/releases/download/v0.1.0/tensorrt_tutorials_data.tar.gz)
```
<path>/tensorrt_tutorials $ tar xzvf tensorrt_tutorials_data.tar.gz 
./nvidia_tftrt_blog_sample/resnetV150_frozen.pb
./nvidia_tftrt_blog_sample/resnetV150_TRTFP16.pb
./nvidia_tftrt_blog_sample/resnetV150_TRTFP32.pb
./nvidia_tftrt_blog_sample/resnetV150_TRTINT8Calib.pb
./nvidia_tftrt_blog_sample/resnetV150_TRTINT8.pb
./nvidia_tftrt_dli_resource/tensorrt/coco/annotations/captions_train2017.json
./nvidia_tftrt_dli_resource/tensorrt/coco/annotations/captions_val2017.json
./nvidia_tftrt_dli_resource/tensorrt/coco/annotations/instances_train2017.json
./nvidia_tftrt_dli_resource/tensorrt/coco/annotations/instances_val2017.json
./nvidia_tftrt_dli_resource/tensorrt/coco/annotations/person_keypoints_train2017.json
./nvidia_tftrt_dli_resource/tensorrt/coco/annotations/person_keypoints_val2017.json
```
#### nvidia_tftrt_blog_sample
#### nvidia_tftrt_dli_resource
* Download `tensorflow/models`
  ```
  git clone https://github.com/tensorflow/models.git 
  ```
* Edit `.bashrc`
  ```
  export PYTHONPATH=$PYTHONPATH:<your_path>/tensorflow/models:<your_path>/tensorflow/models/research:<your_path>/tensorflow/models/research/slim
  ```  
* Follow the [instruction](https://github.com/tensorflow/models/blob/master/research/object_detection/g3doc/installation.md#protobuf-compilation)
  ```
  # From tensorflow/models/research/
  protoc object_detection/protos/*.proto --python_out=.
  ```
* Download trained model data 
  * [pet_face_detection](https://github.com/stereoboy/tensorrt_tutorials/releases/download/v0.1.0/pet_models.tar.gz)
  * [ball_detection](https://github.com/stereoboy/tensorrt_tutorials/releases/download/v0.1.0/ball_models.tar.gz)

* Extract trained model data
  ```
  $ cd ./nvidia_tftrt_dli_resource
  tar xzvf ball_models.tar.gz
  ``` 
  ```
  $ tree -d ./nvidia_tftrt_dli_resource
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
### Run
* Build optimized model based on native trained frozen model
```
$ python3 test_ball_detection.py
```
* Restore & run
```
$ python3 test_ball_detection_restore.py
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