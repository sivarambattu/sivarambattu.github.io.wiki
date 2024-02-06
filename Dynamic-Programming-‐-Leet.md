https://leetcode.com/problems/partition-array-for-maximum-sum/submissions/1166378518/?envType=daily-question&envId=2024-02-03

```
from functools import cache
class Solution:
    def maxSumAfterPartitioning(self, arr: List[int], k: int) -> int:
        
        cache = [0] * (len(arr) + 1)

        for start_idx in range(len(arr)-1, -1, -1):
            cache[start_idx] = max(
                max(arr[start_idx:j+1])*(j-start_idx+1) + cache[j+1]
                for j in range(start_idx, min(start_idx+k, len(arr)))
            )

        return cache[0]

    def maxSumAfterPartitioning_v1(self, arr: List[int], k: int) -> int:
        
        @cache
        def func(start_idx):
            if start_idx == len(arr):
                return 0
            
            return max(
                max(arr[start_idx:j+1])*(j-start_idx+1) + func(j+1)
                for j in range(start_idx, min(start_idx+k, len(arr)))
            )


        return func(0)
```