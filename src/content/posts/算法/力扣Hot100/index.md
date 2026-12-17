---
slug: "力扣-Hot-100"
title: Leetcode Hot 100
published: 2026-12-10
description: "整理 Hot 100 题单"
tags: [算法]
category: 算法
draft: false
private: false
---

<a href="https://leetcode.cn/studyplan/top-100-liked/" target="_blank" rel="noopener noreferrer">力扣官方 Hot 100 题单</a>

## 哈希（3 题）

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>1. <a href="https://leetcode.cn/problems/two-sum/" target="_blank" rel="noopener noreferrer">两数之和</a></span><span style="white-space:nowrap;font-size:0.8em;color:#00AF9B">简单</span></span>

给定整数数组和目标值，返回和为目标值的两个不同元素的下标。

```text
输入：nums = [2,7,11,15], target = 9
输出：[0,1]
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>2. <a href="https://leetcode.cn/problems/group-anagrams/" target="_blank" rel="noopener noreferrer">字母异位词分组</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FFB800">中等</span></span>

将字符串按字符及其出现次数分组。

```text
输入：strs = ["eat", "tea", "tan", "ate", "nat", "bat"]
输出：[["bat"],["nat","tan"],["ate","eat","tea"]]
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>3. <a href="https://leetcode.cn/problems/longest-consecutive-sequence/" target="_blank" rel="noopener noreferrer">最长连续序列</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FFB800">中等</span></span>

在无序整数数组中求最长连续整数序列的长度，序列元素不必在原数组中相邻。

```text
输入：nums = [100,4,200,1,3,2]
输出：4
```

---

## 双指针（4 题）

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>4. <a href="https://leetcode.cn/problems/move-zeroes/" target="_blank" rel="noopener noreferrer">移动零</a></span><span style="white-space:nowrap;font-size:0.8em;color:#00AF9B">简单</span></span>

原地把零移到末尾，保持其余元素的相对顺序。

```text
输入：nums = [0,1,0,3,12]
输出：[1,3,12,0,0]
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>5. <a href="https://leetcode.cn/problems/container-with-most-water/" target="_blank" rel="noopener noreferrer">盛最多水的容器</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FFB800">中等</span></span>

选两条竖线，使较短线的高度乘以两线间距最大，返回该面积。

![图5](5.jpg)

```text
输入：[1,8,6,2,5,4,8,3,7]
输出：49
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>6. <a href="https://leetcode.cn/problems/3sum/" target="_blank" rel="noopener noreferrer">三数之和</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FFB800">中等</span></span>

找出所有和为零且不重复的三元组。

```text
输入：nums = [-1,0,1,2,-1,-4]
输出：[[-1,-1,2],[-1,0,1]]
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>7. <a href="https://leetcode.cn/problems/trapping-rain-water/" target="_blank" rel="noopener noreferrer">接雨水</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FF2D55">困难</span></span>

给定柱状地形，求下雨后能储存的总水量。

![图7](7.png)

```text
输入：height = [0,1,0,2,1,0,1,3,2,1,2,1]
输出：6
```

---

## 滑动窗口（2 题）

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>8. <a href="https://leetcode.cn/problems/longest-substring-without-repeating-characters/" target="_blank" rel="noopener noreferrer">无重复字符的最长子串</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FFB800">中等</span></span>

求不含重复字符的最长连续子串长度。

```text
输入：s = "abcabcbb"
输出：3
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>9. <a href="https://leetcode.cn/problems/find-all-anagrams-in-a-string/" target="_blank" rel="noopener noreferrer">找到字符串中所有字母异位词</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FFB800">中等</span></span>

返回字符串中所有与目标串互为字母异位词的子串起点。

```text
输入：s = "cbaebabacd", p = "abc"
输出：[0,6]
```

---

## 子串（3 题）

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>10. <a href="https://leetcode.cn/problems/subarray-sum-equals-k/" target="_blank" rel="noopener noreferrer">和为 K 的子数组</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FFB800">中等</span></span>

统计元素和等于 K 的连续非空子数组。

```text
输入：nums = [1,1,1], k = 2
输出：2
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>11. <a href="https://leetcode.cn/problems/sliding-window-maximum/" target="_blank" rel="noopener noreferrer">滑动窗口最大值</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FF2D55">困难</span></span>

固定长度为 k 的窗口从左往右滑动，依次返回窗口最大值。

```text
输入：nums = [1,3,-1,-3,5,3,6,7], k = 3
输出：[3,3,5,5,6,7]
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>12. <a href="https://leetcode.cn/problems/minimum-window-substring/" target="_blank" rel="noopener noreferrer">最小覆盖子串</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FF2D55">困难</span></span>

在 s 中找最短子串，覆盖 t 中每个字符及其出现次数。

```text
输入：s = "ADOBECODEBANC", t = "ABC"
输出："BANC"
```

---

## 普通数组（5 题）

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>13. <a href="https://leetcode.cn/problems/maximum-subarray/" target="_blank" rel="noopener noreferrer">最大子数组和</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FFB800">中等</span></span>

求连续非空子数组能达到的最大和。

```text
输入：nums = [-2,1,-3,4,-1,2,1,-5,4]
输出：6
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>14. <a href="https://leetcode.cn/problems/merge-intervals/" target="_blank" rel="noopener noreferrer">合并区间</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FFB800">中等</span></span>

把所有有交集的区间合并，返回互不重叠的区间。

```text
输入：intervals = [[1,3],[2,6],[8,10],[15,18]]
输出：[[1,6],[8,10],[15,18]]
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>15. <a href="https://leetcode.cn/problems/rotate-array/" target="_blank" rel="noopener noreferrer">轮转数组</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FFB800">中等</span></span>

把数组原地向右循环移动 k 位。

```text
输入：nums = [1,2,3,4,5,6,7], k = 3
输出：[5,6,7,1,2,3,4]
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>16. <a href="https://leetcode.cn/problems/product-of-array-except-self/" target="_blank" rel="noopener noreferrer">除了自身以外数组的乘积</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FFB800">中等</span></span>

对每个位置，返回除该位置外其余元素的乘积。

```text
输入：nums = [1,2,3,4]
输出：[24,12,8,6]
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>17. <a href="https://leetcode.cn/problems/first-missing-positive/" target="_blank" rel="noopener noreferrer">缺失的第一个正数</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FF2D55">困难</span></span>

在线性时间、常数额外空间内找出未出现的最小正整数。

```text
输入：nums = [1,2,0]
输出：3
```

---

## 矩阵（4 题）

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>18. <a href="https://leetcode.cn/problems/set-matrix-zeroes/" target="_blank" rel="noopener noreferrer">矩阵置零</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FFB800">中等</span></span>

若矩阵某位置为零，原地将其所在行和列清零。

![图18-1](18-1.jpg)

![图18-2](18-2.jpg)

```text
输入：matrix = [[1,1,1],[1,0,1],[1,1,1]]
输出：[[1,0,1],[0,0,0],[1,0,1]]
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>19. <a href="https://leetcode.cn/problems/spiral-matrix/" target="_blank" rel="noopener noreferrer">螺旋矩阵</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FFB800">中等</span></span>

从左上角开始顺时针逐圈读出矩阵元素。

![图19-1](19-1.jpg)

![图19-2](19-2.jpg)

```text
输入：matrix = [[1,2,3],[4,5,6],[7,8,9]]
输出：[1,2,3,6,9,8,7,4,5]
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>20. <a href="https://leetcode.cn/problems/rotate-image/" target="_blank" rel="noopener noreferrer">旋转图像</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FFB800">中等</span></span>

将正方形矩阵原地顺时针旋转 90 度。

![图20-1](20-1.jpg)

![图20-2](20-2.jpg)

```text
输入：matrix = [[1,2,3],[4,5,6],[7,8,9]]
输出：[[7,4,1],[8,5,2],[9,6,3]]
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>21. <a href="https://leetcode.cn/problems/search-a-2d-matrix-ii/" target="_blank" rel="noopener noreferrer">搜索二维矩阵 II</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FFB800">中等</span></span>

判断目标值是否出现在行列各自升序的矩阵中。

![图21-1](21-1.jpg)

![图21-2](21-2.jpg)

```text
输入：matrix = [[1,4,7,11,15],[2,5,8,12,19],[3,6,9,16,22],[10,13,14,17,24],[18,21,23,26,30]], target = 5
输出：true
```

---

## 链表（14 题）

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>22. <a href="https://leetcode.cn/problems/intersection-of-two-linked-lists/" target="_blank" rel="noopener noreferrer">相交链表</a></span><span style="white-space:nowrap;font-size:0.8em;color:#00AF9B">简单</span></span>

返回两条链表首次共享的节点，若无交点则返回空。

![图22-1](22-1.png)

![图22-2](22-2.png)

![图22-3](22-3.png)

![图22-4](22-4.png)

```text
输入：intersectVal = 8, listA = [4,1,8,4,5], listB = [5,6,1,8,4,5], skipA = 2, skipB = 3
输出：Intersected at '8'
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>23. <a href="https://leetcode.cn/problems/reverse-linked-list/" target="_blank" rel="noopener noreferrer">反转链表</a></span><span style="white-space:nowrap;font-size:0.8em;color:#00AF9B">简单</span></span>

反转单链表的连接方向并返回新头节点。

![图23-1](23-1.jpg)

![图23-2](23-2.jpg)

```text
输入：head = [1,2,3,4,5]
输出：[5,4,3,2,1]
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>24. <a href="https://leetcode.cn/problems/palindrome-linked-list/" target="_blank" rel="noopener noreferrer">回文链表</a></span><span style="white-space:nowrap;font-size:0.8em;color:#00AF9B">简单</span></span>

判断链表从两端读取的值是否相同。

![图24-1](24-1.jpg)

![图24-2](24-2.jpg)

```text
输入：head = [1,2,2,1]
输出：true
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>25. <a href="https://leetcode.cn/problems/linked-list-cycle/" target="_blank" rel="noopener noreferrer">环形链表</a></span><span style="white-space:nowrap;font-size:0.8em;color:#00AF9B">简单</span></span>

判断链表是否存在能沿 next 回到先前节点的环。

![图25-1](25-1.png)

![图25-2](25-2.png)

![图25-3](25-3.png)

```text
输入：head = [3,2,0,-4], pos = 1
输出：true
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>26. <a href="https://leetcode.cn/problems/linked-list-cycle-ii/" target="_blank" rel="noopener noreferrer">环形链表 II</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FFB800">中等</span></span>

有环时返回环入口节点，无环时返回空。

![图26-1](26-1.png)

![图26-2](26-2.png)

![图26-3](26-3.png)

```text
输入：head = [3,2,0,-4], pos = 1
输出：返回索引为 1 的链表节点
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>27. <a href="https://leetcode.cn/problems/merge-two-sorted-lists/" target="_blank" rel="noopener noreferrer">合并两个有序链表</a></span><span style="white-space:nowrap;font-size:0.8em;color:#00AF9B">简单</span></span>

合并两条升序链表，返回合并后的头节点。

![图27](27.jpg)

```text
输入：l1 = [1,2,4], l2 = [1,3,4]
输出：[1,1,2,3,4,4]
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>28. <a href="https://leetcode.cn/problems/add-two-numbers/" target="_blank" rel="noopener noreferrer">两数相加</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FFB800">中等</span></span>

两条链表以低位在前存储整数，返回同样格式的和。

![图28](28.jpg)

```text
输入：l1 = [2,4,3], l2 = [5,6,4]
输出：[7,0,8]
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>29. <a href="https://leetcode.cn/problems/remove-nth-node-from-end-of-list/" target="_blank" rel="noopener noreferrer">删除链表的倒数第 N 个结点</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FFB800">中等</span></span>

删除链表倒数第 n 个节点并返回头节点。

![图29](29.jpg)

```text
输入：head = [1,2,3,4,5], n = 2
输出：[1,2,3,5]
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>30. <a href="https://leetcode.cn/problems/swap-nodes-in-pairs/" target="_blank" rel="noopener noreferrer">两两交换链表中的节点</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FFB800">中等</span></span>

成对交换相邻节点，末尾落单节点保留。

![图30](30.jpg)

```text
输入：head = [1,2,3,4]
输出：[2,1,4,3]
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>31. <a href="https://leetcode.cn/problems/reverse-nodes-in-k-group/" target="_blank" rel="noopener noreferrer">K 个一组翻转链表</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FF2D55">困难</span></span>

每满 k 个节点反转一组，不足一组的末尾保持原序。

![图31-1](31-1.jpg)

![图31-2](31-2.jpg)

```text
输入：head = [1,2,3,4,5], k = 2
输出：[2,1,4,3,5]
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>32. <a href="https://leetcode.cn/problems/copy-list-with-random-pointer/" target="_blank" rel="noopener noreferrer">随机链表的复制</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FFB800">中等</span></span>

深拷贝链表，并保留各节点的 next 和 random 指向关系。

![图32-1](32-1.png)

![图32-2](32-2.png)

![图32-3](32-3.png)

```text
输入：head = [[7,null],[13,0],[11,4],[10,2],[1,0]]
输出：[[7,null],[13,0],[11,4],[10,2],[1,0]]
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>33. <a href="https://leetcode.cn/problems/sort-list/" target="_blank" rel="noopener noreferrer">排序链表</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FFB800">中等</span></span>

将链表按节点值升序排序。

![图33-1](33-1.jpg)

![图33-2](33-2.jpg)

```text
输入：head = [4,2,1,3]
输出：[1,2,3,4]
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>34. <a href="https://leetcode.cn/problems/merge-k-sorted-lists/" target="_blank" rel="noopener noreferrer">合并 K 个升序链表</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FF2D55">困难</span></span>

合并 k 条升序链表。

```text
输入：lists = [[1,4,5],[1,3,4],[2,6]]
输出：[1,1,2,3,4,4,5,6]
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>35. <a href="https://leetcode.cn/problems/lru-cache/" target="_blank" rel="noopener noreferrer">LRU 缓存</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FFB800">中等</span></span>

实现支持读取和写入的固定容量缓存，满时淘汰最久未使用的条目。

```text
输入：LRUCache(2), put(1, 10), put(2, 20), get(1), put(3, 30), get(2)
输出：[null, null, null, 10, null, -1]
```

---

## 二叉树（15 题）

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>36. <a href="https://leetcode.cn/problems/binary-tree-inorder-traversal/" target="_blank" rel="noopener noreferrer">二叉树的中序遍历</a></span><span style="white-space:nowrap;font-size:0.8em;color:#00AF9B">简单</span></span>

按左子树、根、右子树的顺序返回节点值。

![图36](36.jpg)

```text
输入：root = [1,null,2,3]
输出：[1,3,2]
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>37. <a href="https://leetcode.cn/problems/maximum-depth-of-binary-tree/" target="_blank" rel="noopener noreferrer">二叉树的最大深度</a></span><span style="white-space:nowrap;font-size:0.8em;color:#00AF9B">简单</span></span>

求根到最深叶子的路径节点数。

![图37](37.jpg)

```text
输入：root = [3,9,20,null,null,15,7]
输出：3
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>38. <a href="https://leetcode.cn/problems/invert-binary-tree/" target="_blank" rel="noopener noreferrer">翻转二叉树</a></span><span style="white-space:nowrap;font-size:0.8em;color:#00AF9B">简单</span></span>

交换树中每个节点的左右子树。

![图38-1](38-1.jpg)

![图38-2](38-2.jpg)

```text
输入：root = [4,2,7,1,3,6,9]
输出：[4,7,2,9,6,3,1]
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>39. <a href="https://leetcode.cn/problems/symmetric-tree/" target="_blank" rel="noopener noreferrer">对称二叉树</a></span><span style="white-space:nowrap;font-size:0.8em;color:#00AF9B">简单</span></span>

判断二叉树是否关于根左右镜像对称。

![图39-1](39-1.png)

![图39-2](39-2.png)

```text
输入：root = [1,2,2,3,4,4,3]
输出：true
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>40. <a href="https://leetcode.cn/problems/diameter-of-binary-tree/" target="_blank" rel="noopener noreferrer">二叉树的直径</a></span><span style="white-space:nowrap;font-size:0.8em;color:#00AF9B">简单</span></span>

求任意两个节点间最长路径的边数。

![图40](40.jpg)

```text
输入：root = [1,2,3,4,5]
输出：3
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>41. <a href="https://leetcode.cn/problems/binary-tree-level-order-traversal/" target="_blank" rel="noopener noreferrer">二叉树的层序遍历</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FFB800">中等</span></span>

从上往下按层返回节点值，每层从左到右。

![图41](41.jpg)

```text
输入：root = [3,9,20,null,null,15,7]
输出：[[3],[9,20],[15,7]]
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>42. <a href="https://leetcode.cn/problems/convert-sorted-array-to-binary-search-tree/" target="_blank" rel="noopener noreferrer">将有序数组转换为二叉搜索树</a></span><span style="white-space:nowrap;font-size:0.8em;color:#00AF9B">简单</span></span>

将升序数组转换为高度平衡的二叉搜索树。

![图42-1](42-1.jpg)

![图42-2](42-2.jpg)

![图42-3](42-3.jpg)

```text
输入：nums = [-10,-3,0,5,9]
输出：[0,-3,9,-10,null,5]
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>43. <a href="https://leetcode.cn/problems/validate-binary-search-tree/" target="_blank" rel="noopener noreferrer">验证二叉搜索树</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FFB800">中等</span></span>

判断每个节点的左子树是否全小于它且右子树全大于它。

![图43-1](43-1.jpg)

![图43-2](43-2.jpg)

```text
输入：root = [2,1,3]
输出：true
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>44. <a href="https://leetcode.cn/problems/kth-smallest-element-in-a-bst/" target="_blank" rel="noopener noreferrer">二叉搜索树中第 K 小的元素</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FFB800">中等</span></span>

返回二叉搜索树按值升序排列的第 k 个元素。

![图44-1](44-1.jpg)

![图44-2](44-2.jpg)

```text
输入：root = [3,1,4,null,2], k = 1
输出：1
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>45. <a href="https://leetcode.cn/problems/binary-tree-right-side-view/" target="_blank" rel="noopener noreferrer">二叉树的右视图</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FFB800">中等</span></span>

从树的右侧观察，逐层返回能看到的节点值。

![图45-1](45-1.png)

![图45-2](45-2.png)

```text
输入：root = [1,2,3,null,5,null,4]
输出：[1,3,4]
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>46. <a href="https://leetcode.cn/problems/flatten-binary-tree-to-linked-list/" target="_blank" rel="noopener noreferrer">二叉树展开为链表</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FFB800">中等</span></span>

原地把二叉树展成按前序排列、只用右指针连接的链表。

![图46](46.jpg)

```text
输入：root = [1,2,5,3,4,null,6]
输出：[1,null,2,null,3,null,4,null,5,null,6]
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>47. <a href="https://leetcode.cn/problems/construct-binary-tree-from-preorder-and-inorder-traversal/" target="_blank" rel="noopener noreferrer">从前序与中序遍历序列构造二叉树</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FFB800">中等</span></span>

根据同一棵树的前序和中序遍历还原二叉树。

![图47](47.jpg)

```text
输入：preorder = [3,9,20,15,7], inorder = [9,3,15,20,7]
输出：[3,9,20,null,null,15,7]
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>48. <a href="https://leetcode.cn/problems/path-sum-iii/" target="_blank" rel="noopener noreferrer">路径总和 III</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FFB800">中等</span></span>

统计沿父节点向子节点走、节点值之和等于目标值的路径数。

![图48](48.jpg)

```text
输入：root = [10,5,-3,3,2,null,11,3,-2,null,1], targetSum = 8
输出：3
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>49. <a href="https://leetcode.cn/problems/lowest-common-ancestor-of-a-binary-tree/" target="_blank" rel="noopener noreferrer">二叉树的最近公共祖先</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FFB800">中等</span></span>

返回二叉树中同时包含两个指定节点的最深祖先。

![图49](49.png)

```text
输入：root = [3,5,1,6,2,0,8,null,null,7,4], p = 5, q = 1
输出：3
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>50. <a href="https://leetcode.cn/problems/binary-tree-maximum-path-sum/" target="_blank" rel="noopener noreferrer">二叉树中的最大路径和</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FF2D55">困难</span></span>

求二叉树中任意非空路径能达到的最大节点值之和。

![图50-1](50-1.jpg)

![图50-2](50-2.jpg)

```text
输入：root = [1,2,3]
输出：6
```

---

## 图论（4 题）

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>51. <a href="https://leetcode.cn/problems/number-of-islands/" target="_blank" rel="noopener noreferrer">岛屿数量</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FFB800">中等</span></span>

统计网格中由上下左右相邻陆地组成的岛屿数。

```text
输入：grid = [
  ['1','1','1','1','0'],
  ['1','1','0','1','0'],
  ['1','1','0','0','0'],
  ['0','0','0','0','0']
]
输出：1
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>52. <a href="https://leetcode.cn/problems/rotting-oranges/" target="_blank" rel="noopener noreferrer">腐烂的橘子</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FFB800">中等</span></span>

腐烂每分钟传播到上下左右相邻的橘子，求全部腐烂所需时间，无法完成则返回 -1。

![图52](52.png)

```text
输入：grid = [[2,1,1],[1,1,0],[0,1,1]]
输出：4
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>53. <a href="https://leetcode.cn/problems/course-schedule/" target="_blank" rel="noopener noreferrer">课程表</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FFB800">中等</span></span>

给定课程先修依赖，判断能否修完所有课程。

```text
输入：numCourses = 2, prerequisites = [[1,0]]
输出：true
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>54. <a href="https://leetcode.cn/problems/implement-trie-prefix-tree/" target="_blank" rel="noopener noreferrer">实现 Trie (前缀树)</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FFB800">中等</span></span>

实现前缀树，支持插入词、检查完整词以及查询前缀。

```text
输入：Trie(), insert("cat"), search("cat"), search("ca"), startsWith("ca")
输出：[null, null, true, false, true]
```

---

## 回溯（8 题）

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>55. <a href="https://leetcode.cn/problems/permutations/" target="_blank" rel="noopener noreferrer">全排列</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FFB800">中等</span></span>

返回互不相同的整数的所有排列。

```text
输入：nums = [1,2,3]
输出：[[1,2,3],[1,3,2],[2,1,3],[2,3,1],[3,1,2],[3,2,1]]
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>56. <a href="https://leetcode.cn/problems/subsets/" target="_blank" rel="noopener noreferrer">子集</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FFB800">中等</span></span>

枚举互不相同元素的所有子集。

```text
输入：nums = [1,2,3]
输出：[[],[1],[2],[1,2],[3],[1,3],[2,3],[1,2,3]]
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>57. <a href="https://leetcode.cn/problems/letter-combinations-of-a-phone-number/" target="_blank" rel="noopener noreferrer">电话号码的字母组合</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FFB800">中等</span></span>

根据电话键盘映射，枚举数字串对应的所有字母组合。

![图57](57.png)

```text
输入：digits = "23"
输出：["ad","ae","af","bd","be","bf","cd","ce","cf"]
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>58. <a href="https://leetcode.cn/problems/combination-sum/" target="_blank" rel="noopener noreferrer">组合总和</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FFB800">中等</span></span>

求和等于目标值的组合，同一候选数可重复使用。

```text
输入：candidates = [2,3,6,7], target = 7
输出：[[2,2,3],[7]]
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>59. <a href="https://leetcode.cn/problems/generate-parentheses/" target="_blank" rel="noopener noreferrer">括号生成</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FFB800">中等</span></span>

生成由 n 对括号组成的所有合法字符串。

```text
输入：n = 3
输出：["((()))","(()())","(())()","()(())","()()()"]
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>60. <a href="https://leetcode.cn/problems/word-search/" target="_blank" rel="noopener noreferrer">单词搜索</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FFB800">中等</span></span>

判断能否在网格中沿相邻格拼出单词，每格最多用一次。

![图60-1](60-1.jpg)

![图60-2](60-2.jpg)

![图60-3](60-3.jpg)

```text
输入：board = [['A','B','C','E'],['S','F','C','S'],['A','D','E','E']], word = "ABCCED"
输出：true
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>61. <a href="https://leetcode.cn/problems/palindrome-partitioning/" target="_blank" rel="noopener noreferrer">分割回文串</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FFB800">中等</span></span>

枚举将字符串切成若干回文子串的所有方式。

```text
输入：s = "aab"
输出：[["a","a","b"],["aa","b"]]
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>62. <a href="https://leetcode.cn/problems/n-queens/" target="_blank" rel="noopener noreferrer">N 皇后</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FF2D55">困难</span></span>

在 n×n 棋盘上摆放 n 个互不攻击的皇后，返回所有布局。

![图62](62.jpg)

```text
输入：n = 4
输出：[[".Q..","...Q","Q...","..Q."],["..Q.","Q...","...Q",".Q.."]]
```

---

## 二分查找（6 题）

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>63. <a href="https://leetcode.cn/problems/search-insert-position/" target="_blank" rel="noopener noreferrer">搜索插入位置</a></span><span style="white-space:nowrap;font-size:0.8em;color:#00AF9B">简单</span></span>

在升序数组中返回目标下标，找不到则返回应插入的位置。

```text
输入：nums = [1,3,5,6], target = 5
输出：2
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>64. <a href="https://leetcode.cn/problems/search-a-2d-matrix/" target="_blank" rel="noopener noreferrer">搜索二维矩阵</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FFB800">中等</span></span>

判断目标是否存在于按行展开后整体升序的矩阵中。

![图64-1](64-1.jpg)

![图64-2](64-2.jpg)

```text
输入：matrix = [[1,3,5,7],[10,11,16,20],[23,30,34,60]], target = 3
输出：true
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>65. <a href="https://leetcode.cn/problems/find-first-and-last-position-of-element-in-sorted-array/" target="_blank" rel="noopener noreferrer">在排序数组中查找元素的第一个和最后一个位置</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FFB800">中等</span></span>

找出升序数组中目标值首次和末次出现的下标，缺失时返回 [-1,-1]。

```text
输入：nums = [5,7,7,8,8,10], target = 8
输出：[3,4]
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>66. <a href="https://leetcode.cn/problems/search-in-rotated-sorted-array/" target="_blank" rel="noopener noreferrer">搜索旋转排序数组</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FFB800">中等</span></span>

在无重复元素的旋转升序数组中找目标下标，不存在则返回 -1。

```text
输入：nums = [4,5,6,7,0,1,2], target = 0
输出：4
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>67. <a href="https://leetcode.cn/problems/find-minimum-in-rotated-sorted-array/" target="_blank" rel="noopener noreferrer">寻找旋转排序数组中的最小值</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FFB800">中等</span></span>

求无重复元素的旋转升序数组的最小值。

```text
输入：nums = [3,4,5,1,2]
输出：1
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>68. <a href="https://leetcode.cn/problems/median-of-two-sorted-arrays/" target="_blank" rel="noopener noreferrer">寻找两个正序数组的中位数</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FF2D55">困难</span></span>

求两个升序数组合并后的中位数。

```text
输入：nums1 = [1,3], nums2 = [2]
输出：2.00000
```

---

## 栈（5 题）

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>69. <a href="https://leetcode.cn/problems/valid-parentheses/" target="_blank" rel="noopener noreferrer">有效的括号</a></span><span style="white-space:nowrap;font-size:0.8em;color:#00AF9B">简单</span></span>

检查不同类型的括号是否都正确配对与嵌套。

```text
输入：s = "()"
输出：true
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>70. <a href="https://leetcode.cn/problems/min-stack/" target="_blank" rel="noopener noreferrer">最小栈</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FFB800">中等</span></span>

实现支持常数时间入栈、出栈、取栈顶和取最小值的栈。

```text
输入：["MinStack","push","push","push","getMin","pop","top","getMin"]
[[],[-2],[0],[-3],[],[],[],[]]
输出：[null,null,null,null,-3,null,0,-2]
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>71. <a href="https://leetcode.cn/problems/decode-string/" target="_blank" rel="noopener noreferrer">字符串解码</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FFB800">中等</span></span>

把 k[片段] 展开为 k 个片段，并处理嵌套编码。

```text
输入：s = "3[a]2[bc]"
输出："aaabcbc"
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>72. <a href="https://leetcode.cn/problems/daily-temperatures/" target="_blank" rel="noopener noreferrer">每日温度</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FFB800">中等</span></span>

对每个日期返回距下一个更暖日期的天数，没有则返回零。

```text
输入：temperatures = [73,74,75,71,69,72,76,73]
输出：[1,1,4,2,1,1,0,0]
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>73. <a href="https://leetcode.cn/problems/largest-rectangle-in-histogram/" target="_blank" rel="noopener noreferrer">柱状图中最大的矩形</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FF2D55">困难</span></span>

求柱状图中能容纳的最大矩形面积。

![图73-1](73-1.jpg)

![图73-2](73-2.jpg)

```text
输入：heights = [2,1,5,6,2,3]
输出：10
```

---

## 堆（3 题）

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>74. <a href="https://leetcode.cn/problems/kth-largest-element-in-an-array/" target="_blank" rel="noopener noreferrer">数组中的第K个最大元素</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FFB800">中等</span></span>

返回数组排序后第 k 大的元素，重复值计入排名。

```text
输入：[3,2,1,5,6,4], k = 2
输出：5
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>75. <a href="https://leetcode.cn/problems/top-k-frequent-elements/" target="_blank" rel="noopener noreferrer">前 K 个高频元素</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FFB800">中等</span></span>

找出出现频率最高的 k 个元素。

```text
输入：nums = [1,1,1,2,2,3], k = 2
输出：[1,2]
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>76. <a href="https://leetcode.cn/problems/find-median-from-data-stream/" target="_blank" rel="noopener noreferrer">数据流的中位数</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FF2D55">困难</span></span>

实现可不断加入整数并查询当前中位数的数据结构。

```text
输入：MedianFinder(), addNum(1), addNum(3), findMedian(), addNum(5), findMedian()
输出：[null, null, null, 2, null, 3]
```

---

## 贪心算法（4 题）

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>77. <a href="https://leetcode.cn/problems/best-time-to-buy-and-sell-stock/" target="_blank" rel="noopener noreferrer">买卖股票的最佳时机</a></span><span style="white-space:nowrap;font-size:0.8em;color:#00AF9B">简单</span></span>

只允许先买后卖各一次，求股票最大利润。

```text
输入：[7,1,5,3,6,4]
输出：5
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>78. <a href="https://leetcode.cn/problems/jump-game/" target="_blank" rel="noopener noreferrer">跳跃游戏</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FFB800">中等</span></span>

每项表示从当前位置能跳的最远距离，判断能否到达末尾。

```text
输入：nums = [2,3,1,1,4]
输出：true
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>79. <a href="https://leetcode.cn/problems/jump-game-ii/" target="_blank" rel="noopener noreferrer">跳跃游戏 II</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FFB800">中等</span></span>

求从首项跳到末项的最少次数。

```text
输入：nums = [2,3,1,1,4]
输出：2
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>80. <a href="https://leetcode.cn/problems/partition-labels/" target="_blank" rel="noopener noreferrer">划分字母区间</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FFB800">中等</span></span>

尽量多切分字符串，使每种字母只出现在其中一段，返回各段长度。

```text
输入：s = "ababcbacadefegdehijhklij"
输出：[9,7,8]
```

---

## 动态规划（10 题）

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>81. <a href="https://leetcode.cn/problems/climbing-stairs/" target="_blank" rel="noopener noreferrer">爬楼梯</a></span><span style="white-space:nowrap;font-size:0.8em;color:#00AF9B">简单</span></span>

每次上一级或两级，计算恰好走完 n 级的方案数。

```text
输入：n = 2
输出：2
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>82. <a href="https://leetcode.cn/problems/pascals-triangle/" target="_blank" rel="noopener noreferrer">杨辉三角</a></span><span style="white-space:nowrap;font-size:0.8em;color:#00AF9B">简单</span></span>

生成杨辉三角的前指定行。

![图82](82.gif)

```text
输入：numRows = 5
输出：[[1],[1,1],[1,2,1],[1,3,3,1],[1,4,6,4,1]]
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>83. <a href="https://leetcode.cn/problems/house-robber/" target="_blank" rel="noopener noreferrer">打家劫舍</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FFB800">中等</span></span>

不能抢相邻房屋，求可获得的最大金额。

```text
输入：[1,2,3,1]
输出：4
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>84. <a href="https://leetcode.cn/problems/perfect-squares/" target="_blank" rel="noopener noreferrer">完全平方数</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FFB800">中等</span></span>

求组成 n 的完全平方数的最少项数。

```text
输入：n = 12
输出：3
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>85. <a href="https://leetcode.cn/problems/coin-change/" target="_blank" rel="noopener noreferrer">零钱兑换</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FFB800">中等</span></span>

硬币面额可重复使用，求凑够金额的最小枚数，不可达则返回 -1。

```text
输入：coins = [1, 2, 5], amount = 11
输出：3
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>86. <a href="https://leetcode.cn/problems/word-break/" target="_blank" rel="noopener noreferrer">单词拆分</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FFB800">中等</span></span>

判断字符串能否由字典中的单词依次拼成，单词可重复用。

```text
输入：s = "leetcode", wordDict = ["leet", "code"]
输出：true
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>87. <a href="https://leetcode.cn/problems/longest-increasing-subsequence/" target="_blank" rel="noopener noreferrer">最长递增子序列</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FFB800">中等</span></span>

求严格递增子序列的最大长度。

```text
输入：nums = [10,9,2,5,3,7,101,18]
输出：4
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>88. <a href="https://leetcode.cn/problems/maximum-product-subarray/" target="_blank" rel="noopener noreferrer">乘积最大子数组</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FFB800">中等</span></span>

求连续非空子数组可达到的最大乘积。

```text
输入：nums = [2,3,-2,4]
输出：6
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>89. <a href="https://leetcode.cn/problems/partition-equal-subset-sum/" target="_blank" rel="noopener noreferrer">分割等和子集</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FFB800">中等</span></span>

判断能否把正整数数组分成元素和相等的两个子集。

```text
输入：nums = [1,5,11,5]
输出：true
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>90. <a href="https://leetcode.cn/problems/longest-valid-parentheses/" target="_blank" rel="noopener noreferrer">最长有效括号</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FF2D55">困难</span></span>

求合法括号连续子串的最大长度。

```text
输入：s = "(()"
输出：2
```

---

## 多维动态规划（5 题）

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>91. <a href="https://leetcode.cn/problems/unique-paths/" target="_blank" rel="noopener noreferrer">不同路径</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FFB800">中等</span></span>

只能向右或向下移动，求穿过矩形网格的路径数。

![图91](91.png)

```text
输入：m = 3, n = 7
输出：28
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>92. <a href="https://leetcode.cn/problems/minimum-path-sum/" target="_blank" rel="noopener noreferrer">最小路径和</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FFB800">中等</span></span>

只能向右或向下移动，求从左上到右下的最小路径元素和。

![图92](92.jpg)

```text
输入：grid = [[1,3,1],[1,5,1],[4,2,1]]
输出：7
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>93. <a href="https://leetcode.cn/problems/longest-palindromic-substring/" target="_blank" rel="noopener noreferrer">最长回文子串</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FFB800">中等</span></span>

找出字符串中最长的连续回文片段。

```text
输入：s = "babad"
输出："bab"
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>94. <a href="https://leetcode.cn/problems/longest-common-subsequence/" target="_blank" rel="noopener noreferrer">最长公共子序列</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FFB800">中等</span></span>

求两个字符串公共子序列的最大长度。

```text
输入：text1 = "abcde", text2 = "ace"
输出：3
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>95. <a href="https://leetcode.cn/problems/edit-distance/" target="_blank" rel="noopener noreferrer">编辑距离</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FFB800">中等</span></span>

求通过插入、删除或替换字符将一个词变成另一个词的最少操作次数。

```text
输入：word1 = "horse", word2 = "ros"
输出：3
```

---

## 技巧（5 题）

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>96. <a href="https://leetcode.cn/problems/single-number/" target="_blank" rel="noopener noreferrer">只出现一次的数字</a></span><span style="white-space:nowrap;font-size:0.8em;color:#00AF9B">简单</span></span>

其余整数都出现两次，找出只出现一次的整数。

```text
输入：nums = [2,2,1]
输出：1
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>97. <a href="https://leetcode.cn/problems/majority-element/" target="_blank" rel="noopener noreferrer">多数元素</a></span><span style="white-space:nowrap;font-size:0.8em;color:#00AF9B">简单</span></span>

找出出现次数超过数组长度一半的元素。

```text
输入：nums = [3,2,3]
输出：3
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>98. <a href="https://leetcode.cn/problems/sort-colors/" target="_blank" rel="noopener noreferrer">颜色分类</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FFB800">中等</span></span>

原地将只含 0、1、2 的数组按颜色顺序排列。

```text
输入：nums = [2,0,2,1,1,0]
输出：[0,0,1,1,2,2]
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>99. <a href="https://leetcode.cn/problems/next-permutation/" target="_blank" rel="noopener noreferrer">下一个排列</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FFB800">中等</span></span>

原地改为字典序中的下一个排列，若不存在则返回最小排列。

```text
输入：nums = [1,2,3]
输出：[1,3,2]
```

### <span style="display:inline-flex;width:100%;align-items:baseline;justify-content:space-between;gap:0.6em"><span>100. <a href="https://leetcode.cn/problems/find-the-duplicate-number/" target="_blank" rel="noopener noreferrer">寻找重复数</a></span><span style="white-space:nowrap;font-size:0.8em;color:#FFB800">中等</span></span>

在 n+1 个取值为 1 到 n 的整数中找出重复的那个数。

```text
输入：nums = [1,3,4,2,2]
输出：2
```
