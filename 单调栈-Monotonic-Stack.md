
单调栈的核心在于理解栈中元素的含义




题目
- [1776. Car Fleet II]()


- [1793. Maximum Score of a Good Subarray]()



## next greater/ smaller和subarray结合
原理和重要结论：
- 暴力计算所有的subarray和每个subarray的极值，起码是O(n^3)的解。所以我们算数组中每个数作为极值贡献给了多少个subarray，这样能做到O(n)的时间复杂度。
- 已知arr[i]是范围(p, q)的极值（最大值/最小值），则有(i - p)*(q - i)个subarray以arr[i]为极值.
  - 推导原理：任意以(p, i]为左边界，(i, q)为右边界的subarray都以arr[i]为极值，所以一共有(i - p) * (q - i)个subarray
- 在找左右边界时，要保证不漏解，不重复解，则有且仅有一边要在mono stack中取等号



题目
- [907. Sum of Subarray Minimums](https://leetcode.com/problems/sum-of-subarray-minimums/): 模板题
- [2104. Sum of Subarray Ranges]()





## 常用函数
```py
    def getNextLessPos(self, nums: List[int]) -> List[int]:
        n = len(nums)
        nextLess = [0] * n
        
        stack = [[-float('inf'), n]]
        for i in reversed(range(n)):
            while len(stack) > 0 and stack[-1][0] >= nums[i]:
                stack.pop(-1)
          
            nextLess[i] = stack[-1][1]
            stack.append([nums[i], i])
            
        return nextLess
            
    def getPrevLessPos(self, nums: List[int]) -> List[int]:
        n = len(nums)
        prevLess = [0] * n
        stack = [[-math.inf, -1]]
        for i in range(n):
            while len(stack) > 0 and stack[-1][0] >= nums[i]:
                stack.pop(-1)
          
            prevLess[i] = stack[-1][1]
            stack.append([nums[i], i])
            
        return prevLess
        
            
    def getNextLessEqualPos(self, nums: List[int]) -> List[int]:
        n = len(nums)
        nextLessEqual = [0] * n
        
        stack = [[-float('inf'), n]]
        for i in reversed(range(n)):
            while len(stack) > 0 and stack[-1][0] > nums[i]:
                stack.pop(-1)
          
            nextLessEqual[i] = stack[-1][1]
            stack.append([nums[i], i])
            
        return nextLessEqual
            
    def getPrevLessEqualPos(self, nums: List[int]) -> List[int]:
        n = len(nums)
        prevLessEqual = [0] * n
        stack = [[-math.inf, -1]]
        for i in range(n):
            while len(stack) > 0 and stack[-1][0] > nums[i]:
                stack.pop(-1)
          
            prevLessEqual[i] = stack[-1][1]
            stack.append([nums[i], i])
            
        return prevLessEqual

    def getNextGreaterPos(self, nums: List[int]) -> List[int]:
        n = len(nums)
        nextGreater = [0] * n
        
        stack = [[float('inf'), n]]
        for i in reversed(range(n)):
            while len(stack) > 0 and stack[-1][0] <= nums[i]:
                stack.pop(-1)
          
            nextGreater[i] = stack[-1][1]
            stack.append([nums[i], i])
            
        return nextGreater
```

# the farest smaller/larger
- [962. Maximum Width Ramp](https://leetcode.com/problems/maximum-width-ramp/)
- [1124. Longest Well-Performing Interval](https://leetcode.com/problems/longest-well-performing-interval/)

单调栈+其他元素
- [316. Remove Duplicate Letters](https://leetcode.com/problems/remove-duplicate-letters/)
