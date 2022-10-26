
本质是差分数组

<img width="643" alt="image" src="https://user-images.githubusercontent.com/5662692/194591390-266e3ece-9e10-4342-958c-736b004d90b6.png">

[来源](https://youtu.be/tReqj-t0rq0?t=283)


题目：
- [732. My Calendar III]()
- [1854. Maximum Population Year]()

模板
```py
from sortedcontainers import SortedDict

class Solution:
    def maximumPopulation(self, logs: List[List[int]]) -> int:
        maxCount = 0
        result = 0
        sortedDict = SortedDict()
        
        for start, end in logs:
            sortedDict[start] = sortedDict.get(start, 0) + 1
            sortedDict[end] = sortedDict.get(end, 0) - 1
            
        curCount = 0
        for year, count in sortedDict.items():
            curCount += count
            if curCount > maxCount:
                maxCount = curCount
                result = year 
            
        return result
```