**前缀和主要适用的场景是原始数组不会被修改的情况下，频繁查询某个区间的累加和** 。

前缀和数组下标的定义，指的是边界线， 而不再是index
![image](https://user-images.githubusercontent.com/5662692/194176977-cf79e2d9-aac8-46bd-a924-c5c98daad1d3.png)


模板
```py
presum = {-1:0}
for i, num in enumerate(nums):
    presum[i] = presum[i-1] + num

# get [i, j] sum
sumVal = presum[j] - presum[i-1]
```
