---
id: 56
title: 合并区间
difficulty: medium
category: 数组            
tags: [排序, 数组]                  
date: 2026-11-29
juejin: ""                
---

# 56. 合并区间

> [原题链接](https://leetcode.cn/problems/merge-intervals/)

## 描述

以数组 intervals 表示若干个区间的集合，其中单个区间为 intervals[i] = [starti, endi] 。请你合并所有重叠的区间，并返回 一个不重叠的区间数组，该数组需恰好覆盖输入中的所有区间 。

## 思路

1.排序：先按照区间起点 start 升序排序；
2.遍历合并：维护结果数组，依次取出当前区间，和结果数组最后一个区间对比：
- 如果当前区间起点 ≤ 最后区间终点 → 重叠，合并（更新终点为两者最大值）
- 不重叠 → 直接推入结果数组

## 代码

```javascript
function merge(intervals) {
    if (intervals.length === 0) {
        return [];
    }

    intervals.sort((a, b) => a[0] - b[0]);
    const res = [intervals[0]];
    for (let i = 1; i < intervals.length; i++) {
        const cur = intervals[i];
        const last = res[res.length - 1];
        if (cur[0] <= last[1]) {
            last[1] = Math.max(last[1], cur[1]);
        } else {
            res.push(cur);
        }
    }
    return res;
}
```

## 复杂度分析

- 时间复杂度：O(nlogn)
- 空间复杂度：O(logn)
