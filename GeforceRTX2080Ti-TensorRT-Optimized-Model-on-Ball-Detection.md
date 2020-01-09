## Contents
* [2020-01-09](#2020-01-09)
* [2019-10-25](#2019-10-25)

## 2020-01-09
* Configuration
  * TensorRT: **6.0.1.5 + tensorflow v1.14.0**
  * frozen_model: frozen_model_0904.tar.gz
  * name: GeForce RTX 2080 Ti major: 7 minor: 5 memoryClockRate(GHz): 1.545
  * 300x300 input image 

<table>
<tr><th>Trial #0</th><th>Trial #1</th></tr>
<tr><td>

|  Name  |  Mean (ms) |  Std (ms)  |
|  ----  |  --------- |  --------  |
| Natv#0 | 5.4212     | 0.3331     |
| Natv#1 | 6.6334     | 0.5562     |
| FP32#0 | 3.5058     | 0.1398     |
| FP32#1 | 3.5751     | 0.0878     |
| FP16#0 | 3.2060     | 0.3817     |
| FP16#1 | 3.2173     | 0.1207     |
| INT8#0 | 3.0957     | 0.1963     |
| INT8#1 | 3.1420     | 0.1471     |

</td><td>

|  Name  |  Mean (ms) |  Std (ms)  |
|  ----  |  --------- |  --------  |
| Natv#0 | 5.3805     | 0.2739     |
| Natv#1 | 6.5614     | 0.2559     |
| FP32#0 | 3.5369     | 0.1934     |
| FP32#1 | 3.5284     | 0.0698     |
| FP16#0 | 3.1591     | 0.1591     |
| FP16#1 | 3.1861     | 0.1384     |
| INT8#0 | 3.0761     | 0.1033     |
| INT8#1 | 3.1299     | 0.1040     |
</td></tr>

<tr><th>Trial #2</th><th>Trial #3</th></tr>

<tr><td>

|  Name  |  Mean (ms) |  Std (ms)  |
|  ----  |  --------- |  --------  |
| Natv#0 | 5.5248     | 0.2698     |
| Natv#1 | 6.4762     | 0.2358     |
| FP32#0 | 3.4757     | 0.0636     |
| FP32#1 | 3.5312     | 0.0619     |
| FP16#0 | 3.1082     | 0.0687     |
| FP16#1 | 3.2092     | 0.2020     |
| INT8#0 | 3.0632     | 0.0644     |
| INT8#1 | 3.1077     | 0.1887     |

</td><td>

|  Name  |  Mean (ms) |  Std (ms)  |
|  ----  |  --------- |  --------  |
| Natv#0 | 5.4929     | 0.5903     |
| Natv#1 | 6.5617     | 0.5876     |
| FP32#0 | 3.5990     | 0.6352     |
| FP32#1 | 3.5641     | 0.0823     |
| FP16#0 | 3.1284     | 0.0675     |
| FP16#1 | 3.2350     | 0.1073     |
| INT8#0 | 3.0812     | 0.0790     |
| INT8#1 | 3.1384     | 0.1663     |

</td></tr> </table>

## 2019-10-25
* Configuration
  * TensorRT: 5.1.5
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

