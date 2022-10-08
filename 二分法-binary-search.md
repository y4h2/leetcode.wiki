


# 二分法的一般应用

二分搜索的套路比较固定，如果遇到一个算法问题，能够确定 x, f(x), target 分别是什么，并写出单调函数 f 的代码。


875. Koko Eating Bananas
这题珂珂吃香蕉的速度就是自变量 x，吃完所有香蕉所需的时间就是单调函数 f(x)，target 就是吃香蕉的时间限制 H。


浮点数二分法

模板
```py
lo, hi = 0, n
while lo + 1e-6 < hi:
    mid = (lo + hi) / 2

    # do something
    result = ...
    if result <= target:
        hi = mid
    else:
        lo = mid

return hi
```

例题
774. Minimize Max Distance to Gas Station
mid表示加油站之间的最小距离， 原始加油站之间的最大距离为上限，0为下限，target是k。 每次根据mid，求至少需要多少新加油站才能达到mid.
