```
# Inspired from the post: https://qsantos.fr/2024/01/04/dynamic-programming-is-not-black-magic/
# Longest common subsequence
# S1 = {B, C, D, A, A, C, D}
# S2 = {A, C, D, B, A, C}
# {C, D, A, C}

def lcs(s1, s2):
    if len(s1) == 0  or len(s2) == 0:
        return []
    if s1[0] == s2[0]:
        return [s1[0]] + lcs(s1[1:], s2[1:])
    else:
        l1 = lcs(s1[1:], s2)
        l2 = lcs(s1, s2[1:])
        if len(l1) > len(l2):
            return l1
        return l2

# print(lcs([2,3,4,1,1,3,4], [1,3,4,2,1,3]))
# ❯ time python3 lcs.py
# [3, 4, 1, 3]
# python3 lcs.py  0.01s user 0.00s system 92% cpu 0.018 total

# print(lcs([2,3,4,1,1,3,4]*2, [1,3,4,2,1,3]*2))
# ❯ time python3 lcs.py 
# [3, 4, 1, 1, 3, 4, 2, 1, 3]
# python3 lcs.py  0.03s user 0.01s system 94% cpu 0.044 total
    
# print(lcs([2,3,4,1,1,3,4]*3, [1,3,4,2,1,3]*3))
# ❯ time python3 lcs.py 
# [3, 4, 1, 1, 3, 4, 2, 3, 1, 3, 4, 2, 1, 3]
# python3 lcs.py  2.35s user 0.01s system 99% cpu 2.373 total
    
# print(lcs([2,3,4,1,1,3,4]*4, [1,3,4,2,1,3]*4))
 # ❯ time python3 lcs.py 
# [3, 4, 1, 1, 3, 4, 2, 3, 1, 3, 4, 2, 3, 1, 3, 4, 2, 1, 3]
# python3 lcs.py  538.97s user 1.28s system 99% cpu 9:00.71 total

from functools import cache

def lcs_v2(s1, s2):
    @cache
    def lcs(idx1, idx2):
        if idx1 == len(s1) or idx2 == len(s2):
            return []
        if s1[idx1] == s2[idx2]:
            return [s1[idx1]] + lcs(idx1+1, idx2+1)
        else:
            l1 = lcs(idx1+1, idx2)
            l2 = lcs(idx1, idx2+1)
            if len(l1) > len(l2):
                return l1
            return l2
    
    return lcs(0,0)

# print(lcs_v2([2,3,4,1,1,3,4], [1,3,4,2,1,3]))
# ❯ time python3 lcs.py 
# [3, 4, 1, 3]
# python3 lcs.py  0.02s user 0.01s system 86% cpu 0.027 total

# print(lcs_v2([2,3,4,1,1,3,4]*3, [1,3,4,2,1,3]*3))
# ❯ time python3 lcs.py 
# [3, 4, 1, 1, 3, 4, 2, 3, 1, 3, 4, 2, 1, 3]
# python3 lcs.py  1.93s user 0.01s system 99% cpu 1.944 total

# print(lcs_v2([2,3,4,1,1,3,4]*4, [1,3,4,2,1,3]*4))
# ❯ time python3 lcs.py 
# [3, 4, 1, 1, 3, 4, 2, 3, 1, 3, 4, 2, 3, 1, 3, 4, 2, 1, 3]
# python3 lcs.py  0.02s user 0.01s system 92% cpu 0.026 total

# print(lcs_v2([2,3,4,1,1,3,4]*5, [1,3,4,2,1,3]*5))
# ❯ time python3 lcs.py 
# [3, 4, 1, 1, 3, 4, 2, 3, 1, 3, 4, 2, 3, 1, 3, 4, 2, 3, 1, 3, 4, 2, 1, 3]
# python3 lcs.py  0.02s user 0.01s system 91% cpu 0.031 total


def lcs_v3(s1, s2):
    s1_len = len(s1)
    s2_len = len(s2)
    cache = [[None]*(s2_len+1) for _ in range(s1_len+1)]
    def lcs(idx1, idx2):
        if cache[idx1][idx2] is not None:
            return cache[idx1][idx2]
        if idx1 == s1_len or idx2 == s2_len:
            cache[idx1][idx2] = []
        elif s1[idx1] == s2[idx2]:
            cache[idx1][idx2] = [s1[idx1]] + lcs(idx1+1, idx2+1)
        else:
            l1 = lcs(idx1+1, idx2)
            l2 = lcs(idx1, idx2+1)
            if len(l1) > len(l2):
                cache[idx1][idx2] = l1
            else:
                cache[idx1][idx2] = l2
        return cache[idx1][idx2]
    
    return lcs(0,0)

# print(lcs_v3([2,3,4,1,1,3,4]*5, [1,3,4,2,1,3]*5))
# ❯ time python3 lcs.py 
# [3, 4, 1, 1, 3, 4, 2, 3, 1, 3, 4, 2, 3, 1, 3, 4, 2, 3, 1, 3, 4, 2, 1, 3]
# python3 lcs.py  0.02s user 0.01s system 92% cpu 0.031 total


def lcs_v4(s1, s2):
    s1_len = len(s1)
    s2_len = len(s2)

    cache = [[None]*(s2_len+1) for _ in range(s1_len+1)]
    for idx1 in range(s1_len, -1, -1):
        for idx2 in range(s2_len, -1, -1):
            if idx1 == s1_len or idx2 == s2_len:
                cache[idx1][idx2] = []
            elif s1[idx1] == s2[idx2]:
                cache[idx1][idx2] = [s1[idx1]] + cache[idx1+1][idx2+1]
            else:
                l1 = cache[idx1+1][idx2]
                l2 = cache[idx1][idx2+1]
                if len(l1) > len(l2):
                    cache[idx1][idx2] = l1
                else:
                    cache[idx1][idx2] = l2
    return cache[0][0]

# print(lcs_v4([2,3,4,1,1,3,4], [1,3,4,2,1,3]))
# ❯ time  python3 lcs.py  
# [3, 4, 1, 3]
# python3 lcs.py  0.01s user 0.01s system 92% cpu 0.021 total

print(lcs_v4([2,3,4,1,1,3,4]*5, [1,3,4,2,1,3]*5))
# ❯ time  python3 lcs.py  
# [3, 4, 1, 1, 3, 4, 2, 3, 1, 3, 4, 2, 3, 1, 3, 4, 2, 3, 1, 3, 4, 2, 1, 3]
# python3 lcs.py  0.02s user 0.01s system 92% cpu 0.026 total

```