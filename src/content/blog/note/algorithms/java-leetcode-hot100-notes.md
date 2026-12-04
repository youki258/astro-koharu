---
title: "重拾 Java 刷 LeetCode Hot 100：常用写法与 API 速查"
link: java-leetcode-hot100-notes
date: 2026-12-04T21:18:51+08:00
description: "重拾 Java 刷 LeetCode Hot 100 前 10 题的个人笔记，整理方法签名、集合泛型、链表引用与树递归的典型写法，文末附常用 API 速查表。"
tags: [Java, LeetCode, Hot100]
categories: [[笔记, 算法]]
colophon: [ai-lead]
---

隔了一阵重新用 Java 刷 LeetCode Hot 100。之前用 C++ 写过一些数据结构题，换回 Java 之后，发现真正需要重新熟悉的其实是几类固定的语法习惯和集合写法。这里把前 10 题里几个有代表性的点整理成一篇笔记。

## 方法签名与返回值

力扣评测看的是方法返回值或原地修改后的入参，动笔前先对齐签名：

- 返回数组（`LC 1. 两数之和`）：直接返回匿名数组 `return new int[]{i, j};`。
- `void` 方法（`LC 283. 移动零`）：原地改传入的 `nums`，不写 `return`。
- 返回链表（`LC 206. 反转链表`）：`return prev;` 交出新链表的头节点引用，评测程序会顺着 `.next` 读完整个链表。

> **注意**
>
> 非 `void` 方法即使题目保证有解，循环外也要补一句兜底返回（如 `return new int[0];`），否则编译不通过。

另外，按题目序号开 DP 数组（`LC 70. 爬楼梯` 的 `int[] dp = new int[n + 1];`）时，前面记得先加 `if (n <= 2) return n;`，防止 `n == 1` 访问 `dp[2]` 越界。

## 集合泛型、HashMap 与栈

Java 集合的泛型参数只能填对象类型，`Map<int, int>` 会直接报错，基本类型要换成包装类（`Integer`、`Character`、`Long`），平时存取由编译器自动装箱拆箱。

`LC 1` 用 `HashMap` 做配对时，按**先查后存**的顺序写，可以避免当前元素和自己配对：

```java
Map<Integer, Integer> map = new HashMap<>();
for (int i = 0; i < nums.length; i++) {
    int need = target - nums[i];
    if (map.containsKey(need)) return new int[]{map.get(need), i};
    map.put(nums[i], i);
}
return new int[0];
```

栈推荐用 `Deque<Character> stack = new ArrayDeque<>();`。做 `LC 20. 有效的括号` 时有两处边界要写齐：

> **提示**
>
> 1. 遇到右括号时判空写在 `||` 左边：`if (stack.isEmpty() || c != stack.pop()) return false;`，利用短路防止空栈 `pop()` 抛异常。
> 2. 遍历结束统一写 `return stack.isEmpty();`，拦住多余的左括号。

## 链表引用与双指针

从 C++ 切到 Java 写链表，最省心的一点是没了 `*` 和 `->`：直接声明 `ListNode slow = head, fast = head;` 指向已有节点即可，无需 `new`。

`LC 206. 反转链表` 的迭代写法固定四步——先用 `next` 暂存后继，反转 `curr.next = prev` 后，最后推进 `curr` 必须用暂存的 `next`：

```java
ListNode prev = null, curr = head;
while (curr != null) {
    ListNode next = curr.next;
    curr.next = prev;
    prev = curr;
    curr = next;
}
return prev;
```

做 `LC 141. 环形链表` 时，快指针一次走两步 `fast.next.next`，循环条件连判两个非空：`while (fast != null && fast.next != null)`。

## 二叉树注释与递归

力扣树题顶部的 `TreeNode` 注释用来展示后台已定义的类结构（`val`、`left`、`right` 与构造方法），提交时后台已经按测试用例建好整棵树并传入根节点 `root`。

前两道树题正好对应递归的两种常见形态：

- **汇总返回值（`LC 104. 二叉树的最大深度`）**：接住左右子树算出来的数字再合并。
- **原地修改（`LC 226. 翻转二叉树`）**：直接交换节点的 `left` 与 `right` 引用，递归调用本身即可完成子树处理，不必接收返回值。

<details>
<summary>展开对照 LC 104 与 LC 226 的代码</summary>

```java
// LC 104：汇总返回值
public int maxDepth(TreeNode root) {
    if (root == null) return 0;
    return Math.max(maxDepth(root.left), maxDepth(root.right)) + 1;
}

// LC 226：原地修改
public TreeNode invertTree(TreeNode root) {
    if (root == null) return null;
    TreeNode temp = root.left;
    root.left = root.right;
    root.right = temp;
    invertTree(root.left);
    invertTree(root.right);
    return root;
}
```

</details>

## 附：Java 刷题常用 API 速查

| 结构 | 声明 | 长度 | 常用方法 |
| --- | --- | --- | --- |
| 数组 | `int[] arr = new int[n];` | `arr.length` | `arr[i]` |
| 字符串 | `String s` | `s.length()` | `s.charAt(i)` |
| 动态数组 | `List<Integer> list = new ArrayList<>();` | `list.size()` | `add(x)` / `get(i)` |
| 哈希表 | `Map<Integer, Integer> map = new HashMap<>();` | `map.size()` | `containsKey(k)` / `get(k)` / `put(k, v)` |
| 栈 | `Deque<Character> stack = new ArrayDeque<>();` | `stack.size()` | `push(x)` / `pop()` / `isEmpty()` |