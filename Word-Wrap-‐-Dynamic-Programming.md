```
# https://qsantos.fr/2024/01/04/dynamic-programming-is-not-black-magic/#1d71982a-5567-4481-b278-15d8251bcee6
# https://www.geeksforgeeks.org/word-wrap-problem-dp-19/
# https://en.wikipedia.org/wiki/Line_wrap_and_word_wrap#Minimum_raggedness

from typing import List


def word_wrap_v1(word_lens: List, line_len: int) -> int:
    """
    Given a list of words and the maximum line length, return minimum cost of arranging.
    Cost = The sum of squared differences b/w line_len & remaining spaces.
    Assumptions: None of the words in the input list are over the line limit(line_len).
    """
    def word_wrap(word_lens: List, line_len: int, remain_len: int) -> int:
        if len(word_lens) == 0:
            return 0
        
        if remain_len == line_len:
            # This is the first word, lets place it and proceed with rest
            return word_wrap(word_lens[1:], line_len, line_len - word_lens[0])
        
        if word_lens[0] + 1 > remain_len:
            # The current word can't fit on this line, go to next line
            return pow(remain_len, 2) + word_wrap(word_lens, line_len, line_len)
        
        return min(
            word_wrap(word_lens[1:], line_len, remain_len - 1 - word_lens[0]), # current line
            pow(remain_len, 2) + word_wrap(word_lens, line_len, line_len), # next line
        )

    return word_wrap(word_lens, line_len, line_len)    



# print(word_wrap_v1([3, 2, 2, 5]*20, 6))


from functools import cache
import json

def word_wrap_v2(word_lens: List, line_len: int) -> int:
    """
    Given a list of words and the maximum line length, return minimum cost of arranging.
    Cost = The sum of squared differences b/w line_len & remaining spaces.
    Assumptions: None of the words in the input list are over the line limit(line_len).
    """
    @cache
    def word_wrap(word_lens: str, line_len: int, remain_len: int) -> int:
        word_lens = json.loads(word_lens)
        if len(word_lens) == 0:
            return 0
        
        if remain_len == line_len:
            # This is the first word, lets place it and proceed with rest
            return word_wrap(json.dumps(word_lens[1:]), line_len, line_len - word_lens[0])
        
        if word_lens[0] + 1 > remain_len:
            # The current word can't fit on this line, go to next line
            return pow(remain_len, 2) + word_wrap(json.dumps(word_lens), line_len, line_len)
        
        return min(
            word_wrap(json.dumps(word_lens[1:]), line_len, remain_len - 1 - word_lens[0]), # current line
            pow(remain_len, 2) + word_wrap(json.dumps(word_lens), line_len, line_len), # next line
        )

    return word_wrap(json.dumps(word_lens), line_len, line_len)    

# print(word_wrap_v2([3, 2, 2, 5]*20, 6))
# 219
# python3 word_wrap.py  0.02s user 0.01s system 80% cpu 0.042 total

# print(word_wrap_v2([3, 2, 2, 5]*40, 6))
# 439
# python3 word_wrap.py  0.03s user 0.01s system 95% cpu 0.036 total


def word_wrap_v3(word_lens: List, line_len: int) -> int:
    """
    Given a list of words and the maximum line length, return minimum cost of arranging.
    Cost = The sum of squared differences b/w line_len & remaining spaces.
    Assumptions: None of the words in the input list are over the line limit(line_len).
    """
    @cache
    def word_wrap(word_lens_idx: int, remain_len: int) -> int:
        if word_lens_idx == len(word_lens):
            return 0
        
        if remain_len == line_len:
            # This is the first word, lets place it and proceed with rest
            return word_wrap(word_lens_idx + 1, line_len - word_lens[word_lens_idx])
        
        if word_lens[word_lens_idx] + 1 > remain_len:
            # The current word can't fit on this line, go to next line
            return pow(remain_len, 2) + word_wrap(word_lens_idx, line_len)
        
        return min(
            word_wrap(word_lens_idx + 1, remain_len - 1 - word_lens[word_lens_idx]), # current line
            pow(remain_len, 2) + word_wrap(word_lens_idx, line_len), # next line
        )

    return word_wrap(0, line_len)    

# print(word_wrap_v3([3, 2, 2, 5]*20, 6))
# 219
# python3 word_wrap.py  0.02s user 0.01s system 85% cpu 0.026 total

# print(word_wrap_v3([3, 2, 2, 5]*40, 6))
# 439
# python3 word_wrap.py  0.02s user 0.01s system 94% cpu 0.029 total



def word_wrap_v4(word_lens: List, line_len: int) -> int:
    """
    Given a list of words and the maximum line length, return minimum cost of arranging.
    Cost = The sum of squared differences b/w line_len & remaining spaces.
    Assumptions: None of the words in the input list are over the line limit(line_len).
    """

    cache = [[None]*(line_len+1) for _ in range(len(word_lens)+1)]

    for word_lens_idx in range(len(word_lens), -1, -1):
        for remain_len in range(line_len, -1, -1):
            if word_lens_idx == len(word_lens):
                cache[word_lens_idx][remain_len] = 0
            elif remain_len == line_len:
                cache[word_lens_idx][remain_len] = cache[word_lens_idx+1][line_len - word_lens[word_lens_idx]]
            elif word_lens[word_lens_idx] + 1 > remain_len:
                cache[word_lens_idx][remain_len] = pow(remain_len, 2) + cache[word_lens_idx][line_len]
            else:
                cache[word_lens_idx][remain_len] = min(
                    cache[word_lens_idx + 1][remain_len - 1 - word_lens[word_lens_idx]],
                    pow(remain_len, 2) + cache[word_lens_idx + 1][line_len - word_lens[word_lens_idx]]
                )

    return cache[0][0]

# print(word_wrap_v4([3, 2, 2, 5]*20, 6))
# 219
# python3 word_wrap.py  0.02s user 0.01s system 93% cpu 0.026 total

# print(word_wrap_v4([3, 2, 2, 5]*40, 6))
# 439
# python3 word_wrap.py  0.02s user 0.01s system 94% cpu 0.023 total




# AAA BB CC DDDDD

# ------    
# AAA BB
# CC
# DDDDD   

# ------    
# AAA
# BB CC
# DDDDD   

```