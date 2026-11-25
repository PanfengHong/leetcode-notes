---
id: 169
title: 多数元素
difficulty: easy         
category: 哈希表           
tags: [哈希表, 摩尔投票法]                  
date: 2026-11-25
juejin: ""               
---

# 169. 多数元素

> [原题链接](https://leetcode.cn/problems/majority-element/)

## 描述

给定一个大小为 n 的数组 nums ，返回其中的多数元素。多数元素是指在数组中出现次数 大于 ⌊ n/2 ⌋ 的元素。

你可以假设数组是非空的，并且给定的数组总是存在多数元素。

## 思路

- 哈希：遍历计数，一旦满足次数直接返回，直观好理解；缺点需要额外空间存计数。
- 摩尔投票：两两抵消，遇到相同元素+1，不同-1；票数为0时更换候选 因为多数元素数量 > n/2，最后剩下的候选一定是答案优势是常数空间；
⚠️ 如果题目不保证一定存在多数元素，投票结果还需要再遍历一次校验数量。

## 代码

哈希：
```javascript
function majorityElement(nums) {
    let map = new Map();
    for (let num of nums) {
        map.set(num, (map.get(num) || 0) + 1);
        if (map.get(num) > nums.length / 2) {
            return num;
        }
    }
    return null;
}
```

摩尔投票法：
```javascript
function majorityElement(nums) {
    let count = 0;
    let candidate = null;
    for (let num of nums) {
        if (count === 0) {
            candidate = num;
        }
        count += (num === candidate ? 1 : -1);
    }
    return candidate;
}
```

## 复杂度分析

哈希：
- 时间复杂度：O(n)
- 空间复杂度：O(n)

摩尔投票法：
- 时间复杂度：O(n)
- 空间复杂度：O(1)
