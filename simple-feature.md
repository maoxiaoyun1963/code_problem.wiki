
![1653546490015](https://user-images.githubusercontent.com/88368643/170430436-4afbd037-b95f-46b8-a5d4-277824e23b7c.jpg)

# 请用Python实现`shift()`和`simple_feature()`两个函数

## `shift()`函数

**输入**
```
    X: 长度为N的一个list of float。N必须大于0，且X内不允许有NaN
    shift_win: 大于0的整数
```

**输出**
```
    长度为N的一个list of float。
```

**定义**

`shift(X, shift_win)`是把输入数组X向前平移`shift_win`个位置的函数。`shift_win`代表向前的平移的窗口数。当向前平移的数据量不足`shift_win`时，返回输入数组的第一个数。

**样例**

`shift(X=[1,2,3,4,5,6,7,8,9],shift_win=3)`的输出结果为`[1,1,1,1,2,3,4,5,6]`

`shift(X=[1,2,3,4,5,6,7,8,9],shift_win=20)`的输出结果为`[1,1,1,1,1,1,1,1,1]`


## `simple_feature()`函数

**输入**
```
    X: 长度为N的一个list of float。N必须大于0，且X内不允许有NaN 
```

**输出**
```
    长度为N的一个list of float。
```

**定义**

请实现以下公式

`(((shift(X=X, shift_win=30) - shift(X=X, shift_win=15)) - (shift(X=X, shift_win=15) - X)) < -1e-13) ? 1 : (shift(X=X, shift_win=1) - X)`

**公式说明**

当list和单独一个数做运算时，代表用list里每个元素和单独的数做运算。例如: `[1,-1,0,10] > 0.0` 应该返回 `[True,False,False,True]`

当list和另一个list做运算时，代表用list里每个元素和另外list里相对应位置的元素做运算。例如: `[1,2,3,4] + [0,1,0,1]` 应该返回 `[1,3,3,5]`

`?` 为标准的条件运算符，定义为 `判断条件 ? 如果判断为True返回的结果 : 如果判断为False返回的结果`。如果返回的结果为一个数就返回那个数，如果返回的结果是list就返回对应位置的元素。例如: `[1,2,3,0] >= 2 ? [1,2,3,4] + 10 : -1` 应该返回 `[-1,12,13,-1]`




## 要求

提交一个完整的可运行的.py文件，要求结构正确，代码简洁清晰，且 **性能尽可能好** 。可使用知名开源基础库，如numpy/pytorch等。

独立完成，算法/API等允许查阅网络/书籍，不可询问他人，不可抄袭。次日提交，时间不严格限制，但建议1小时内完成。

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
    A = numpy.random.random(200000).astype(numpy.float64) * 300 - 160
    toc = time.time()
    print("Data generation time: {} ms.".format((toc - tic) * 1e3))

    tic = time.time()
    B = simple_feature(A)
    toc = time.time()
    print("Computing time: {} ms.".format((toc - tic) * 1e3))
    print("\nsimple_feature() input:\n")
    print(*A,sep=',')
    print("\nsimple_feature() output:\n")
    print(*B,sep=',')
```
