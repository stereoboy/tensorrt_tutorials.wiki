# Contents
* [TensorRT-Optimized Model on **Ball Detection**](https://github.com/stereoboy/tensorrt_tutorials/wiki/TFTRT-Performance-Test#tensorrt-optimized-model-on-ball-detection-num-labels1)
* [TensorRT-Optimized Model on COCO](https://github.com/stereoboy/tensorrt_tutorials/wiki/TFTRT-Performance-Test#tensorrt-optimized-model-on-coco)
* [Performance Verification by Version](https://github.com/stereoboy/tensorrt_tutorials/wiki/TFTRT-Performance-Test#performance-verification-by-version) 

# TensorRT-Optimized Model on **Ball Detection** (Num Labels=1)
## 2019-11-07
### Xavier
* Configuration
  * frozen_model: frozen_model_1008.tar.gz (2 Layers)
  * name: Xavier major: 7 minor: 2 memoryClockRate(GHz): 1.5
  * 300x300 input image
  * MAXN Mode
* Result Table

<table>
<tr><th>Trial #1</th><th>Trial #2</th><th>Trial #3</th></tr>
<tr><td>

|  Name  |  Mean (ms) |  Std (ms)  |
|  ----  |  --------- |  --------  |
| Natv#0 | 16.4362     | 1.0536     |
| Natv#1 | 15.9741     | 0.9583     |
| FP32#0 | 12.7899     | 0.4875     |
| FP32#1 | 13.1085     | 0.5765     |
| FP16#0 | 17.3344     | 1.5256     |
| FP16#1 | 14.5195     | 1.0740     |
| INT8#0 | 10.2896     | 0.3867     |
| INT8#1 | 9.3673     | 0.6543     |

</td><td>

|  Name  |  Mean (ms) |  Std (ms)  |
|  ----  |  --------- |  --------  |
| Natv#0 | 16.7766     | 1.4341     |
| Natv#1 | 16.1763     | 1.0922     |
| FP32#0 | 12.1145     | 0.3669     |
| FP32#1 | 11.9947     | 0.3428     |
| FP16#0 | 9.2679     | 0.8712     |
| FP16#1 | 9.3211     | 0.7777     |
| INT8#0 | 13.3608     | 0.3241     |
| INT8#1 | 11.4201     | 0.3370     |

</td><td>

|  Name  |  Mean (ms) |  Std (ms)  |
|  ----  |  --------- |  --------  |
| Natv#0 | 16.5408     | 1.4451     |
| Natv#1 | 16.2504     | 1.2100     |
| FP32#0 | 12.8942     | 0.3769     |
| FP32#1 | 12.8255     | 0.3048     |
| FP16#0 | 10.2084     | 0.5969     |
| FP16#1 | 10.0501     | 0.5174     |
| INT8#0 | 11.3559     | 0.3109     |
| INT8#1 | 9.9948     | 0.4544     |

</td></tr> </table>

## 2019-11-06
### Xavier
* Configuration
  * frozen_model: frozen_model_0904.tar.gz (6 Layers)
  * name: Xavier major: 7 minor: 2 memoryClockRate(GHz): 1.5
  * 300x300 input image
  * MAXN Mode
* Result Table

<table>
<tr><th>Trial #1</th><th>Trial #2</th><th>Trial #3</th></tr>
<tr><td>

|  Name  |  Mean (ms) |  Std (ms)  |
|  ----  |  --------- |  --------  |
| Natv#0 | 21.6528     | 1.7977     |
| Natv#1 | 20.0205     | 1.5198     |
| FP32#0 | 14.9232     | 0.3982     |
| FP32#1 | 16.5839     | 0.5157     |
| FP16#0 | 11.5746     | 0.4170     |
| FP16#1 | 12.2552     | 0.2627     |
| INT8#0 | 11.9224     | 0.3900     |
| INT8#1 | 10.3178     | 0.4220     |

</td><td>

|  Name  |  Mean (ms) |  Std (ms)  |
|  ----  |  --------- |  --------  |
| Natv#0 | 21.4703     | 1.7460     |
| Natv#1 | 19.5658     | 1.4461     |
| FP32#0 | 14.7634     | 0.3993     |
| FP32#1 | 14.8958     | 0.4429     |
| FP16#0 | 10.7951     | 0.5864     |
| FP16#1 | 11.7234     | 0.4550     |
| INT8#0 | 12.0191     | 0.4513     |
| INT8#1 | 9.4408     | 0.7883     |

</td><td>

|  Name  |  Mean (ms) |  Std (ms)  |
|  ----  |  --------- |  --------  |
| Natv#0 | 20.2586     | 1.5802     |
| Natv#1 | 18.5076     | 1.0733     |
| FP32#0 | 13.2944     | 0.3923     |
| FP32#1 | 14.7770     | 0.3052     |
| FP16#0 | 10.7316     | 0.2988     |
| FP16#1 | 10.7322     | 0.4127     |
| INT8#0 | 11.6717     | 0.4316     |
| INT8#1 | 10.1175     | 0.4458     |

</td></tr> </table>

* Configuration
  * frozen_model: frozen_model_1008.tar.gz (2 Layers)
  * name: Xavier major: 7 minor: 2 memoryClockRate(GHz): 1.5
  * 300x300 input image
  * MAXN Mode
* Result Table

<table>
<tr><th>Trial #1</th><th>Trial #2</th><th>Trial #3</th></tr>
<tr><td>

|  Name  |  Mean (ms) |  Std (ms)  |
|  ----  |  --------- |  --------  |
| Natv#0 | 15.9026     | 0.8880     |
| Natv#1 | 15.8796     | 0.7656     |
| FP32#0 | 13.1118     | 0.7665     |
| FP32#1 | 14.2023     | 0.4404     |
| FP16#0 | 11.0424     | 0.4415     |
| FP16#1 | 11.4921     | 0.4545     |
| INT8#0 | 10.2981     | 0.6129     |
| INT8#1 | 10.5440     | 0.8265     |

</td><td>

|  Name  |  Mean (ms) |  Std (ms)  |
|  ----  |  --------- |  --------  |
| Natv#0 | 17.6204     | 1.3735     |
| Natv#1 | 16.3976     | 0.9445     |
| FP32#0 | 13.8419     | 0.9617     |
| FP32#1 | 14.2235     | 0.2547     |
| FP16#0 | 11.0658     | 0.6195     |
| FP16#1 | 11.0105     | 0.3602     |
| INT8#0 | 10.3512     | 0.4103     |
| INT8#1 | 8.9262     | 0.4024     |

</td><td>

|  Name  |  Mean (ms) |  Std (ms)  |
|  ----  |  --------- |  --------  |
| Natv#0 | 16.6242     | 1.2980     |
| Natv#1 | 15.9381     | 0.7743     |
| FP32#0 | 12.9107     | 0.4903     |
| FP32#1 | 13.3743     | 0.8392     |
| FP16#0 | 10.1153     | 0.5020     |
| FP16#1 | 11.2398     | 0.5397     |
| INT8#0 | 9.4399     | 2.0637     |
| INT8#1 | 9.4478     | 0.6570     |

</td></tr> </table>

## 2019-11-05
### Xavier
* Configuration
  * frozen_model: frozen_model_0904.tar.gz (6 Layers)
  * name: Xavier major: 7 minor: 2 memoryClockRate(GHz): 1.5
  * 300x300 input image
  * MAXN Mode
* Result Table

<table>
<tr><th>Trial #1</th><th>Trial #2</th><th>Trial #3</th></tr>
<tr><td>

|  Name  |  Mean (ms) |  Std (ms)  |
|  ----  |  --------- |  --------  |
| Natv#0 | 20.0416     | 0.9858     |
| Natv#1 | 18.9449     | 0.7709     |
| FP32#0 | 27.2432     | 3.3402     |
| FP32#1 | 23.7674     | 0.7835     |
| FP16#0 | 19.0582     | 1.5879     |
| FP16#1 | 18.6779     | 2.0141     |
| INT8#0 | 10.4087     | 1.2848     |
| INT8#1 | 10.6936     | 0.4231     |

</td><td>

|  Name  |  Mean (ms) |  Std (ms)  |
|  ----  |  --------- |  --------  |
| Natv#0 | 19.5856     | 0.8420     |
| Natv#1 | 19.3598     | 0.8683     |
| FP32#0 | 27.0863     | 3.1778     |
| FP32#1 | 23.7116     | 1.7262     |
| FP16#0 | 23.5981     | 0.8641     |
| FP16#1 | 21.4816     | 3.2198     |
| INT8#0 | 11.4910     | 0.4890     |
| INT8#1 | 10.1934     | 0.3754     |

</td><td>

|  Name  |  Mean (ms) |  Std (ms)  |
|  ----  |  --------- |  --------  |
| Natv#0 | 19.8911     | 0.9115     |
| Natv#1 | 18.9219     | 0.8420     |
| FP32#0 | 28.1443     | 1.5136     |
| FP32#1 | 20.6074     | 1.1272     |
| FP16#0 | 23.6305     | 1.5143     |
| FP16#1 | 21.6376     | 2.9239     |
| INT8#0 | 9.6303     | 0.7510     |
| INT8#1 | 9.6840     | 1.4893     |

</td></tr> </table>

<table>
<tr><th>Trial #4</th><th>Trial #5</th><th>Trial #6</th></tr>
<tr><td>

|  Name  |  Mean (ms) |  Std (ms)  |
|  ----  |  --------- |  --------  |
| Natv#0 | 18.8249     | 1.1070     |
| Natv#1 | 18.3681     | 1.0773     |
| FP32#0 | 20.4628     | 2.5906     |
| FP32#1 | 16.4821     | 1.4010     |
| FP16#0 | 19.6516     | 3.6773     |
| FP16#1 | 15.3391     | 0.9778     |
| INT8#0 | 11.9853     | 0.5568     |
| INT8#1 | 10.4499     | 0.6459     |

</td><td>

|  Name  |  Mean (ms) |  Std (ms)  |
|  ----  |  --------- |  --------  |
| Natv#0 | 18.5098     | 0.9656     |
| Natv#1 | 18.5055     | 1.0543     |
| FP32#0 | 19.4521     | 2.9294     |
| FP32#1 | 17.1985     | 0.4836     |
| FP16#0 | 20.6026     | 3.0809     |
| FP16#1 | 17.3155     | 1.1320     |
| INT8#0 | 14.3379     | 0.9251     |
| INT8#1 | 11.6882     | 0.5134     |

</td><td>

|  Name  |  Mean (ms) |  Std (ms)  |
|  ----  |  --------- |  --------  |
| Natv#0 | 18.6089     | 1.2861     |
| Natv#1 | 18.3470     | 1.0918     |
| FP32#0 | 22.3254     | 4.2295     |
| FP32#1 | 20.3245     | 1.3682     |
| FP16#0 | 21.3646     | 2.2964     |
| FP16#1 | 17.1837     | 0.2695     |
| INT8#0 | 11.6259     | 0.7084     |
| INT8#1 | 11.8338     | 1.0661     |

</td></tr> </table>


* Configuration
  * frozen_model: frozen_model_1008.tar.gz (2 Layers)
  * name: Xavier major: 7 minor: 2 memoryClockRate(GHz): 1.5
  * 300x300 input image
  * MAXN Mode
* Result Table

<table>
<tr><th>Trial #1</th><th>Trial #2</th><th>Trial #3</th></tr>
<tr><td>

|  Name  |  Mean (ms) |  Std (ms)  |
|  ----  |  --------- |  --------  |
| Natv#0 | 18.0407     | 1.5675     |
| Natv#1 | 17.0473     | 1.3853     |
| FP32#0 | 14.2379     | 0.7403     |
| FP32#1 | 15.2926     | 0.6926     |
| FP16#0 | 13.4306     | 1.3412     |
| FP16#1 | 15.3136     | 1.4678     |
| INT8#0 | 10.4240     | 0.9057     |
| INT8#1 | 8.8822     | 0.5607     |

</td><td>

|  Name  |  Mean (ms) |  Std (ms)  |
|  ----  |  --------- |  --------  |
| Natv#0 | 17.1536     | 1.1403     |
| Natv#1 | 16.9210     | 1.3870     |
| FP32#0 | 18.3223     | 2.1233     |
| FP32#1 | 15.6296     | 0.7796     |
| FP16#0 | 11.5586     | 1.0107     |
| FP16#1 | 15.1789     | 0.5081     |
| INT8#0 | 10.1969     | 0.4127     |
| INT8#1 | 9.1894     | 0.8966     |

</td><td>

|  Name  |  Mean (ms) |  Std (ms)  |
|  ----  |  --------- |  --------  |
| Natv#0 | 17.0739     | 1.1801     |
| Natv#1 | 16.8579     | 0.8184     |
| FP32#0 | 15.2110     | 0.3278     |
| FP32#1 | 15.8149     | 1.0479     |
| FP16#0 | 11.3479     | 0.8632     |
| FP16#1 | 11.6041     | 1.4980     |
| INT8#0 | 10.1200     | 0.2725     |
| INT8#1 | 9.7463     | 0.9396     |

</td></tr> </table>

<table>
<tr><th>Trial #4</th><th>Trial #5</th><th>Trial #6</th></tr>
<tr><td>

|  Name  |  Mean (ms) |  Std (ms)  |
|  ----  |  --------- |  --------  |
| Natv#0 | 16.3289     | 1.0179     |
| Natv#1 | 16.5570     | 1.1710     |
| FP32#0 | 22.2700     | 0.8123     |
| FP32#1 | 19.5783     | 1.3593     |
| FP16#0 | 16.8371     | 1.5894     |
| FP16#1 | 15.6951     | 0.6438     |
| INT8#0 | 10.6570     | 0.5804     |
| INT8#1 | 9.6639     | 0.4694     |



</td><td>

|  Name  |  Mean (ms) |  Std (ms)  |
|  ----  |  --------- |  --------  |
| Natv#0 | 16.1738     | 1.2317     |
| Natv#1 | 16.0625     | 1.0965     |
| FP32#0 | 13.8253     | 0.9107     |
| FP32#1 | 14.0610     | 0.6421     |
| FP16#0 | 10.4522     | 0.5934     |
| FP16#1 | 11.5740     | 0.7202     |
| INT8#0 | 9.6777     | 0.5316     |
| INT8#1 | 11.0830     | 0.7517     |


</td><td>

|  Name  |  Mean (ms) |  Std (ms)  |
|  ----  |  --------- |  --------  |
| Natv#0 | 16.4631     | 1.2215     |
| Natv#1 | 16.3926     | 1.1476     |
| FP32#0 | 20.6296     | 2.9079     |
| FP32#1 | 16.4925     | 0.7625     |
| FP16#0 | 13.0800     | 0.9901     |
| FP16#1 | 14.0471     | 0.6519     |
| INT8#0 | 11.0830     | 0.6713     |
| INT8#1 | 10.5351     | 0.4818     |


</td></tr> </table>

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

### Xavier
* Configuration
  * frozen_model: frozen_model_0904.tar.gz
  * name: Xavier major: 7 minor: 2 memoryClockRate(GHz): 1.5
  * 300x300 input image 
  * 15W Mode
* Result Table

<table>
<tr><th>Trial #1</th><th>Trial #2</th></tr>
<tr><td>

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

</td><td>

|  Name  |  Mean (ms) |  Std (ms)  |
|  ----  |  --------- |  --------  |
| Natv#0 | 38.1453     | 7.6432     |
| Natv#1 | 35.6474     | 5.0638     |
| FP32#0 | 31.1150     | 1.3064     |
| FP32#1 | 26.3447     | 0.9235     |
| FP16#0 | 24.7591     | 4.3427     |
| FP16#1 | 21.7024     | 3.6961     |
| INT8#0 | 19.7741     | 4.8653     |
| INT8#1 | 18.7835     | 2.9968     |

</td></tr> </table>

* Configuration
  * frozen_model: frozen_model_1008.tar.gz
  * name: Xavier major: 7 minor: 2 memoryClockRate(GHz): 1.5
  * 300x300 input image
  * 15W Mode
* Result Table

|  Name  |  Mean (ms) |  Std (ms)  |
|  ----  |  --------- |  --------  |
| Natv#0 | 30.6643     | 4.1540     |
| Natv#1 | 34.7203     | 3.7438     |
| FP32#0 | 28.8835     | 0.6941     |
| FP32#1 | 26.3141     | 4.1873     |
| FP16#0 | 24.7972     | 2.8145     |
| FP16#1 | 24.4911     | 1.0932     |
| INT8#0 | 15.9543     | 1.7658     |
| INT8#1 | 16.2979     | 2.5637     |

# TensorRT-Optimized Model on **COCO**

# Performance Verification by Version
| Type | Ubuntu | Cuda | Tensorflow | TensorRT | INT8 (ms) | FP16 (ms) |
| --- | --- | --- | --- | --- | --- | --- |
| docker nvcr.io/nvidia/tensorflow:19.06-py3 | 16.04 | 10.1 | 1.13.1 | 5.1.5 | 2.3 | 2.7 |
| docker nvcr.io/nvidia/tensorflow:19.08-py3 | 18.04 | 10.1 | 1.14.0 | 5.1.5 | 2.7 | 3.0 |
| Native | 18.04 | 10.0 | 1.13.1 | 5.1.5 | 2.3 | 2.7 |
| Native | 18.04 | 10.0 | 1.14.0 | 5.1.5 | Run Failed | Run Failed |
