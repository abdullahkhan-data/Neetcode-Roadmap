# NeetCode Roadmap

My Python solutions to problems from the [NeetCode Roadmap](https://neetcode.io/roadmap), organized by topic.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![LeetCode](https://img.shields.io/badge/Practice-LeetCode-FFA116?style=flat-square&logo=leetcode&logoColor=black)

## Overview

The NeetCode Roadmap is a curated sequence of LeetCode problems for practising data structures and algorithms. This repository tracks my progress through it, one folder per roadmap topic. It is a work in progress and currently covers the first problems of the Arrays & Hashing section.

## What's inside

### Arrays & Hashing

| Problem | Approach | Solution |
|---------|----------|----------|
| Contains Duplicate | Compare list length with set length | [Contains Duplicate.py](Arrays%20and%20Hashing/Contains%20Duplicate.py) |
| Contains Duplicate (earlier attempt) | List-based membership check, kept for comparison | [Wrong submission of Contains Duplicate.py](Arrays%20and%20Hashing/Wrong%20submission%20of%20Contains%20Duplicate.py) |
| Valid Anagram | Compare character counts with `Counter` | [Valid Anagram.py](Arrays%20and%20Hashing/Valid%20Anagram.py) |
| Two Sum | Brute force, O(n²) | [Two Sum.py](Arrays%20and%20Hashing/Two%20Sum.py) |

## Tech stack

- Python 3

## How to run

The files are written in LeetCode's `class Solution` format and are meant to be submitted on LeetCode. To run one locally, add the imports LeetCode provides implicitly (`from typing import List`, `from collections import Counter`) and call the method:

```python
from typing import List
# paste the Solution class here
print(Solution().containsDuplicate([1, 2, 3, 1]))  # True
```

## Project structure

```
.
└── Arrays and Hashing/
    ├── Contains Duplicate.py
    ├── Two Sum.py
    ├── Valid Anagram.py
    └── Wrong submission of Contains Duplicate.py
```

---

Built by [Abdullah Khan](https://abdullahkhan-data.github.io) · [LinkedIn](https://www.linkedin.com/in/ak901d)
