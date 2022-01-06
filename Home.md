## References
* https://developer.download.nvidia.com/video/gputechconf/gtc/2019/presentation/s9926-tensor-core-performance-the-ultimate-guide.pdf
* TensorRT Support Matrix
  * https://docs.nvidia.com/deeplearning/sdk/tensorrt-support-matrix/index.html
## Install on Jetson Xavier
* Install tensorflow on jetson platform
  * https://docs.nvidia.com/deeplearning/frameworks/install-tf-jetson-platform/index.html#install
```sh
sudo python3 -m pip install google-pasta
sudo python3 -m pip install wrapt
sudo python3 -m pip install tensorboard==1.15.0 tensorflow-estimator==1.15.1
sudo python3 -m pip install opt-einsum>=2.3.2
sudo python3 -m pip install keras_preprocessing==1.0.5 keras_applications==1.0.8
sudo python3 -m pip install --pre --extra-index-url https://developer.download.nvidia.com/compute/redist/jp/v43 tensorflow-gpu==1.15.0+nv19.12
```
```sh
sudo python3 -m pip install tqdm
```
## Install on Docker Container
### Nvidia Tensorflow Container 19.10
* https://docs.nvidia.com/deeplearning/sdk/tensorrt-archived/index.html#trt_6
* https://docs.nvidia.com/deeplearning/frameworks/tensorflow-release-notes/rel_19.10.html
* https://docs.nvidia.com/deeplearning/frameworks/tf-trt-user-guide/index.html

```sh
XSOCK=/tmp/.X11-unix
XAUTH=/tmp/.docker.xauth
touch $XAUTH
xauth nlist $DISPLAY | sed -e 's/^..../ffff/' | xauth -f $XAUTH nmerge -

docker run  --gpus=all -dt -it \
        --volume=$XSOCK:$XSOCK:rw \
        --volume=$XAUTH:$XAUTH:rw \
        --env="XAUTHORITY=${XAUTH}" \
        --env="DISPLAY=${DISPLAY}" \
        --env="NVIDIA_DRIVER_CAPABILITIES=all" \
        -v <work_dir>:/work \
        -w /work \
        --privileged \
        --name tf-trt6-con \
   tf-trt6:latest

docker exec -it tf-trt6-con /bin/bash
```
### Deprecated
#### Nvidia Tensorflow Container 19.08 (nvcr.io/nvidia/tensorflow:19.08-py3)
* tensorflow 1.14.0
* tensorRT 5.1.5.0
* https://docs.nvidia.com/deeplearning/frameworks/tensorflow-release-notes/running.html#running
```
$ docker build  -f ./docker/Dockerfile -t tf-trt .
$ docker run --gpus all --privileged --rm --name tf-trt -it -v ~/work2:/work2  tf-trt /bin/bash
```
#### tensorflow 1.13.1-gpu-py3-jupyter
* tensorflow 1.13.1
* tensorRT 5.0.5
* https://docs.nvidia.com/deeplearning/frameworks/tf-trt-release-notes/introduction.html#introduction
#### Nvidia TensorRT Container 19.02
* https://docs.nvidia.com/deeplearning/sdk/tensorrt-container-release-notes/rel_19-02.html#rel_19-02
* TensorRT 5.0.2
  * https://docs.nvidia.com/deeplearning/sdk/tensorrt-release-notes/tensorrt-5.html#rel_5-0-2
  * Matched tensorflow version 1.9
  * CUDA 10.0
  ```
  pip3 install tensorflow-gpu==1.13.1
  pip3 install matplotlib
  pip install tqdm
  ```
  ```
  $ docker pull nvcr.io/nvidia/tensorrt:19.02-py3
  $ docker run --gpus all --name tensorrt_tutorial -u $(id -u):$(id -u) -it -v <src_path>:/work -w /work nvcr.io/nvidia/tensorrt:19.02-py3 /bin/bash
  ```

### Tips
```Dockerfile
RUN useradd -rm -d /home/ubuntu -s /bin/bash -g root -G sudo -u 1000 ubuntu
USER ubuntu
WORKDIR /home/ubuntu
```

## Setup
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
* Edit `.bashrc`
  ```sh
  export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/cuda/lib64:/usr/local/cuda/extras/CUPTI/lib64/
  ```
### nvidia_tftrt_blog_sample
* -
### nvidia_tftrt_dli_resource
* Download `tensorflow/models`
  ```sh
  mkdir -p tensorflow && cd tensorflow
  git clone https://github.com/tensorflow/models.git 
  ```
* Edit `.bashrc`
  ```sh
  export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/cuda/lib64:/usr/local/cuda/extras/CUPTI/lib64/
  export PYTHONPATH=$PYTHONPATH:<your_path>/tensorflow/models:<your_path>/tensorflow/models/research:<your_path>/tensorflow/models/research/slim
  ```  
* Follow the [instruction](https://github.com/tensorflow/models/blob/master/research/object_detection/g3doc/installation.md#protobuf-compilation)
  * **Jetson Pack for Xavier uses Ubuntu 16.04, not 18.04. Must follow the guide for 16.04.**
  ```
  # From tensorflow/models/research/
  protoc object_detection/protos/*.proto --python_out=.
  ```
  * Setups for Jetson Pack
  ```
  sudo apt-get install libfreetype6-dev
  ```
* install additional package
  ```
  pip3 install --user tqdm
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
### Profiling
* need option `--privileged`
* use `tensorflow` log
  * open chrome
    * type `chrome://tracing` on chrome browser
    * load `*.json` file
* `nvvp` (https://docs.nvidia.com/cuda/profiler-users-guide/index.html#visual)
  * get profile
    ```
    nvprof --analysis-metrics -o test.nvprof python3 ./test_ball_detection_restore.py
    ```
  * visualize
    ```
    $ nvvp -vm /usr/lib/jvm/java-8-openjdk-amd64/jre/bin/java  test.nvprof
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