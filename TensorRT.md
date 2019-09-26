# References
* TensorRT Python API Doc `python3-libnvinfer-dev`
  * https://docs.nvidia.com/deeplearning/sdk/tensorrt-api/python_api/index.html
* Python script converting `*.pb` to `*.uff`
  * `python3 /usr/lib/python3.6/dist-packages/uff/bin/convert_to_uff.py`
  * https://devtalk.nvidia.com/default/topic/1044942/tensorrt/write-and-read-a-uff-model/

# How to TensorRT Samples
* There are two resources below
  * `/usr/src/tensorrt/samples` after install tensorrt (`nv-tensorrt-repo-ubuntu1804-cuda10.0-trt5.1.5.0-ga-20190427_1-1_amd64.deb`)
  * https://github.com/NVIDIA/TensorRT.git
  * Source code are slightly different.
# Current Status
* Sample SSD based on *.pb and use TRT (https://github.com/NVIDIA/TensorRT/tree/release/5.1/samples/opensource/sampleUffSSD)
  * only works for `ssd_inception_v2_coco_2017_11_17`
  * not support `ssd_inception_v2_coco_2017_11_17`
