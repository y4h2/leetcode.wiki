
单调栈的核心在于理解栈中元素的含义




题目
- [1776. Car Fleet II]()


- [1793. Maximum Score of a Good Subarray]()



next greater/ smaller和subarray结合
- [2104. Sum of Subarray Ranges]()





常用函数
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


单调栈+其他元素
- [316. Remove Duplicate Letters](https://leetcode.com/problems/remove-duplicate-letters/)
