双指针的核心在于满足单调性，因为单调性而总是向更好的方向发展，而可以忽略导致更坏的选择。



相向双指针
- [11. Container With Most Water](https://leetcode.com/problems/container-with-most-water/)


同向双指针



- [1493. Longest Subarray of 1's After Deleting One Element]()
 sliding window，删去一个元素

- [923. 3Sum With Multiplicity]()
 3指针遍历时，同时统计重复元素


sliding windows
使用滑动窗口的基本条件：1. 往subarray中添加元素（即移动j）和要求的结果是满足单调性的（可能相等）2. 移动i时，是能从subarray中分离结果的

滑动窗口本质上是一个双端队列。

- 保证不漏解

- [904. Fruit Into Baskets]()



- [1248. Count Number of Nice Subarrays]()
- [930. Binary Subarrays With Sum]()
- [992. Subarrays with K Different Integers]()
包含at most k的subarray的个数

- [209. Minimum Size Subarray Sum]()

- [1004. Max Consecutive Ones III]()

- [2401. Longest Nice Subarray](https://leetcode.com/problems/longest-nice-subarray/): 和模板略微不同，因为直接合并nums[j]会导致后面去掉nums[i]难以分离，所以先尝试分离nums[i], 再并入nums[j]. 这种方法更为通用


模板
```py
    def find(nums: List[int]):
        n = len(nums)
        i = -1
        result = 0
        for j in range(n):
            # add nums[j]
            
            while i < j and condition:
                # result here, when condition
                
                i += 1
                result = max(result, j - i)
                
            # result outside, when reverse condition
            
        return result
```


前面的双指针都是基于移动指针j累加和变大，移动指针i加和变小的情况下，但是当不满足该条件时，就需要额外的处理
- [862. Shortest Subarray with Sum at Least K]()
在队列中去掉破坏递增性的值


固定size的window
- [1052. Grumpy Bookstore Owner]()

模板
```py
result = 0
sumVal = 0
for j in range(n):
    if j satisfy condition:
        sumVal += customers[j]
    
    # (i, j]
    i = j - windowSize
    if i >= 0 and i satisfy condition:
        sumVal -= customers[i]
        
    result = max(result, sumVal)
return result
```




较难的双指针通常会和其他数据结构结合




双指针通常会和贪心结合（因为双指针通常只遍历一遍，所以要去掉枚举的情况）
- [1989. Maximum Number of People That Can Be Caught in Tag]()


从其他问题转换成双指针
- [2354. Number of Excellent Pairs]()

```
Given a sorted list of numbers and a target Z, return the number of pairs according to following definition: (X,Y) where X+Y >= Z

Example 1:

Input: arr = [1, 3, 7, 9, 10, 11], Z = 7
Output: 14
```

```py
result = 0
i, j = 0, n-1
while i < j:
    if nums[i] + nums[j] >= k:
        result += j - i
        j -= 1
    else:
        i += 1
return result
```


计算连续元素个数
```py
def count(self, s: str) -> str:
    result = ""
    n = len(s)
    i = 0

    for j in range(n+1):
        if j == n or s[j] != s[i]:
            length = j - i
            result += str(length) + s[i]
            i = j

    return result
```

