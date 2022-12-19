

- [300. Longest Increasing Subsequence](https://leetcode.com/problems/longest-increasing-subsequence/) 模板题
- [1626. Best Team With No Conflicts](https://leetcode.com/problems/best-team-with-no-conflicts/)


模板
```py
class Solution:
    def lengthOfLIS(self, nums: List[int]) -> int:
        n = len(nums)
        dp = [1] * n
        for i in range(n):
            for j in range(i+1, n):
                if nums[j] > nums[i]:
                    dp[j] = max(dp[j], dp[i] + 1)
        
        
        return max(dp)
```