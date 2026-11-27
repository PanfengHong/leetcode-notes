---
id: 283
title: 移动零
difficulty: easy          
category: 双指针           
tags: [双指针]                 
date: 2026-11-27
juejin: ""               
---

# 283. 移动零

> [原题链接](https://leetcode.cn/problems/move-zeroes/)

## 描述

给定一个数组 nums，编写一个函数将所有 0 移动到数组的末尾，同时保持非零元素的相对顺序。

请注意 ，必须在不复制数组的情况下原地对数组进行操作。

## 思路

不复制数组的前提下，通过splice方法对数组进行操作，但同时要注意元素减少后对当前下标和边界的控制

## 代码

```js
function moveZeroes(nums) {
    let i = 0
    for (let j = 0; j < nums.length; j++) {
        if(nums[j] === 0) {
            nums.splice(j, 1);
            nums.push(0);
            j--;
            i--;
        } 
    }
}
```

## 复杂度分析

- 时间复杂度：O(n)
- 空间复杂度：O(1)
