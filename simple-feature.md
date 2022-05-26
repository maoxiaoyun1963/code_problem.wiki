
# 简单Feature实现

## 描述

请用Python实现`shift()`和`simple_feature()`两个函数。

`shift()`输入：
       X: 长度为N的一个list of float。N必须大于0，且输入的list里不允许有NaN。 
       shift_win: 大于0的整数

`shift()`输出：
       长度为N的一个list of float。

`shift(X, shift_win)`是把输入数组X向前平移`shift_win`个位置的函数。`shift_win`代表向前的平移的窗口数。当向前平移的数据量不足`shift_win`时，返回输入数组的第一个数。

例如,`shift(X=[1,2,3,4,5,6,7,8,9],shift_win=3)`的输出结果为`[1,1,1,1,2,3,4,5,6]`。

又例如，`shift(X=[1,2,3,4,5,6,7,8,9],shift_win=20)`的输出结果为`[1,1,1,1,1,1,1,1,1]`。


`simple_feature()`输入：
       X: 长度为N的一个list of float。N必须大于0，且输入的list里不允许有NaN。 

`simple_feature()`输出：
       长度为N的一个list of float。

样例输入：`[45.2, 46.3, 47.8, 45.5, 44.2, 43.1]`

样例输出：`[1，1，1.3，4.2，3.2，-3.4]`

`simple_feature()`函数需要实现以下逻辑：

```
lag_1 = shift(X=X,shift_win=1)
lag_5 = shift(X=X,shift_win=5)
lag_10 = shift(X=X,shift_win=10)

对于`X`里每个元素`element`来说：

	如果 ((lag_10与lag_5的差) 减去 (lag_5与element的差)) 小于 -1e-13, 就返回 1
	如果 ((lag_10与lag_5的差) 减去 (lag_5与element的差)) 大于等于 -1e-13, 就返回 (lag_1 - element)

```

## 要求

提交一个完整的可运行的.py文件，要求结构正确，代码简洁清晰，且性能尽可能好。可使用知名开源基础库，如numpy/pytorch等。

独立完成，算法/API等允许查阅网络/书籍，不可询问他人，不可抄袭。次日提交，时间不严格限制，但建议1h内完成。

程序提供基本测试框架，包含固定的随机数据。


```

#!/usr/bin/env python3

import numpy
import time


'''
  # shift() definition
  # simple_feature() definition
'''

if __name__ == "__main__":
    numpy.random.seed(1)

    tic = time.time()
    A = numpy.random.random(20000000).astype(numpy.float64) * 300 - 160
    toc = time.time()
    print("Data generation time: {} ms.".format((toc - tic) * 1e3))

    tic = time.time()
    B = simple_feature(A)
    toc = time.time()
    print("Computing time: {} ms.".format((toc - tic) * 1e3))
    print("simple_feature() input: {}".format(A))
    print("simple_feature() output: {}".format(B))
```
