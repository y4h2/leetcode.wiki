


# 二分法的一般应用

二分搜索的套路比较固定，如果遇到一个算法问题，能够确定 x, f(x), target 分别是什么，并写出单调函数 f 的代码。


- [875. Koko Eating Bananas]()
这题珂珂吃香蕉的速度就是自变量 x，吃完所有香蕉所需的时间就是单调函数 f(x)，target 就是吃香蕉的时间限制 H。

- [2226. Maximum Candies Allocated to K Children]()
每个人能分到的糖果是x, 按x能分配给多少人是单调函数f(x), target就是最少需要分给k个人。（f(x) >= k）

- [1802. Maximum Value at a Given Index in a Bounded Array]()
x: nums[index]能取的最大值， f(x)以nums[index]为最大值，sum(nums)能取的最小值， target： maxSum


- [1539. Kth Missing Positive Number]()

- [1482. Minimum Number of Days to Make m Bouquets]()
x: day, f(x)第mid天，能做多少bouquet, target: m


- [1283. Find the Smallest Divisor Given a Threshold]()

- [1231. Divide Chocolate]()
x: sweetness, f(x)能分多少块比x大的，target: k+1

- [1011. Capacity To Ship Packages Within D Days]()
x: capacity, f(x)基于x要装多少天， target: D


- [410. Split Array Largest Sum]()
x: max sum of all subarray, f(x)基于x 需要生成多少个subarray, target: k

- [400. Nth Digit]()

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
