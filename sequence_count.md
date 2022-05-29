
![170430436-4afbd037-b95f-46b8-a5d4-277824e23b7c](https://user-images.githubusercontent.com/88368643/170859772-3e2882b9-7145-4aa8-9aaf-fbd69bb2b258.jpg)

# 请用Python实现`sequence_count()`函数

## 定义

m和n为两个大于0且小于4的整数。在平面直角坐标系里，(1,1)到(m,n)一共有m * n个点。在这m * n个点中，我们选取一部分点组成序列，用线段按顺序连接序列里的点。我们对序列有如下要求

* 序列中至少有1一个点
* 不可以重复选择相同的点，所以序列中至多m * n个点
* 在按序连接序列中的点的时候，线段不可以经过尚未出现的点。比如，(1,1)到(1,3)会经过(1,2)，所以[(1,1), (1,3), (1,2)]不是合法的序列（线段(1,1), (1,3)经过了暂时还没出现的(1,2)）。但[(1,2), (1,1), (1,3)]是合法的，因为此时(1,2)在(1,1), (1,3)之前出现过。

给定m和n，要求`sequence_count()`输出合法的序列的总个数

## 输入
```
    m: 大于0且小于4的整数
    n: 大于0且小于4的整数
```
## 输出
```
    一个整数，代表了合法的序列的总个数
```

## 要求

提交一个完整的可运行的.py文件，要求结构正确，代码简洁清晰，且 **性能尽可能好** 。可使用知名开源基础库，如numpy/pytorch等。

独立完成，算法/API等允许查阅网络/书籍，不可询问他人，不可抄袭。次日提交，时间不严格限制，但建议1小时内完成。

题目提供基本测试框架


```

#!/usr/bin/env python3

import numpy
import time


'''
  # sequence_count() definition
'''

if __name__ == "__main__":
    tic = time.time()
    m = numpy.random.randint(low=1,high=4)
    n = numpy.random.randint(low=1,high=4)
    toc = time.time()
    print("Data generation time: {} ms.".format((toc - tic) * 1e3))

    tic = time.time()
    result = sequence_count(m=m,n=n)
    toc = time.time()
    print("Computing time: {} ms.".format((toc - tic) * 1e3))
    print("m: {}".format(m))
    print("n: {}".format(n))
    print("sequence_count result: {}".format(result))
```