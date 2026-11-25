---
id: 136
title: 只出现一次的数字
difficulty: easy          
category: 位运算            
tags: [位运算]                 
date: 2026-11-25
juejin: ""               
---

# 136. 只出现一次的数字

> [原题链接](https://leetcode.cn/problems/single-number/)

## 描述
给你一个 非空 整数数组 nums ，除了某个元素只出现一次以外，其余每个元素均出现两次。找出那个只出现了一次的元素。

你必须设计并实现线性时间复杂度的算法来解决此问题，且该算法只使用常量额外空间。

## 思路

所有的数字都恰好出现了两次，可以使用异或运算来找到唯一的数字。异或运算的特性是：a ^ a = 0 和 a ^ 0 = a。因此，所有出现两次的数字异或后会变成 0，而唯一的数字会保留下来。

## 代码

```javascript
function singleNumber(nums) {
    return nums.reduce((a,b) => a ^ b, 0);
}
```

## 复杂度分析

- 时间复杂度：O(n)
- 空间复杂度：O(1)
