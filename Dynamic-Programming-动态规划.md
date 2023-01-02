Kadane’s Algorithm
求subarray最大连续和
```py
maxVal = -math.inf # 0 如果允许subarray长度为0
dp = 0
for num in nums:
  dp = max(num, num+dp)
  maxVal = max(dp, maxVal)
```





区间型：
需要满足的基本条件： 互斥且连续
{XXXXXXXX} [j XXX i]

- [1335. Minimum Difficulty of a Job Schedule]()
`dp[i][k] = dp[j-1][k-1] + max(j:i)`
- [813. Largest Sum of Averages]()

模板
- 三层循环，注意i和K之间的大小约束
- 边界条件：dp[i][-1]都属于非法情况，min则取-math.inf, max则取math.inf, dp[-1][-1]取0
```py

n = len(nums)
dp = defaultdict(int)
for i in range(n):
    dp[(i,-1)] = -math.inf
        
        
for i in range(n):
    for j in range(i+1):
        for k in range(min(i+1, K)): # K从1开始数， i从0开始数
            dp[(i,k)] = max(dp[(i,k)], dp[(j-1,k-1)] + (do something here)

return dp[(n-1, k-1)]

```

## State Machine
股票和打家劫舍问题




## 状态压缩DP
状态压缩的核心是根据二进制中1的个数来推导状态.
- [2403. Minimum Time to Kill All Monsters](https://leetcode.com/problems/minimum-time-to-kill-all-monsters/)
- [1066. Campus Bikes II](https://leetcode.com/problems/campus-bikes-ii/) 用mask表示被占用的状态
- [1434. Number of Ways to Wear Different Hats to Each Other](https://leetcode.com/problems/number-of-ways-to-wear-different-hats-to-each-other/)
- [1994. The Number of Good Subsets](https://leetcode.com/problems/the-number-of-good-subsets/)