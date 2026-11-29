---
id: 198
title: 打家劫舍
difficulty: medium
category: 动态规划
tags: [动态规划]       
date: 2026-11-29
juejin: ""      
---

# 198. 打家劫舍

> [原题链接](https://leetcode.cn/problems/house-robber/)

## 描述

你是一个专业的小偷，计划偷窃沿街的房屋。每间房内都藏有一定的现金，影响你偷窃的唯一制约因素就是相邻的房屋装有相互连通的防盗系统，如果两间相邻的房屋在同一晚上被小偷闯入，系统会自动报警。

给定一个代表每个房屋存放金额的非负整数数组，计算你 不触动警报装置的情况下 ，一夜之内能够偷窃到的最高金额。

## 思路

核心规则：不能偷相邻两间房子，求最大金额。动态规划思路：
1.dp[i] 表示偷前 i 间房子的最大金额
2.状态转移：

- 偷第 i 间：dp[i] = dp[i-2] + nums[i]
- 不偷第 i 间：dp[i] = dp[i-1]
- 最终：dp[i] = Math.max(dp[i-1], dp[i-2] + nums[i])
3.空间优化：不需要完整 dp 数组，只用两个变量滚动保存前两格结果

## 代码

动态规划实现：
```javascript
function rob(nums) {
    let dp = [];
    dp[0] = nums[0];
    dp[1] = Math.max(nums[0], nums[1]);
    for (let i = 2; i < nums.length; i++) { 
        dp[i] = Math.max(dp[i-1], dp[i-2] + nums[i]);
    }
    return dp[nums.length-1];
}
```

滚动变量实现：
```javascript
function rob(nums) {
    let prev = 0, cur = 0;
    for (let i = 0; i < nums.length; i++) {
        let temp = cur;
        cur = Math.max(prev + nums[i], cur);
        prev = temp;
    }
    return cur;
}
```

## 复杂度分析

动态规划实现：
- 时间复杂度：O(n)
- 空间复杂度：O(n)

滚动变量实现：
- 时间复杂度：O(n)
- 空间复杂度：O(1)
