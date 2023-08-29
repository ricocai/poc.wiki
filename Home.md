About agorithm based on GoLang!（Just for self-learning!）

# array and linked list
最长公共子序列算法
public int lcs(String s1, String s2, int m, int n) {
if (m == 0 || n == 0)
return 0;
if (s1.charAt(m -1) == s2.charAt(n -1))
return 1 + lcs(s1, s2, m -1, n -1);
else
return Math.max(lcs(s1, s2, m, n -1), lcs(s1, s2, m -1, n));
}


## prefix
前缀和主要适用的场景是原始数组不会被修改的情况下，频繁查询某个区间的累加和。  
Presum[i]=sum[0]+…+sum[i-1]


## difference array
差分数组的主要适用场景是频繁对原始数组的某个区间的元素进行增减


## double pointers

## sliding window

`
    /* 滑动窗口算法框架*/
    void slidingWindow(string s, string t) {
        unordered_map<char, int> need, window;
        for (char c : t) need[c]++;
        int left = 0, right = 0;
        int valid = 0;
        while (right < s.size()) {
            // c 是将移入窗口的字符
            char c = s[right];
            // 右移窗口
            right++;
            // 进行窗口内数据的一系列更新
            ...
            /*** debug 输出的位置***/
            printf("window: [%d, %d)\n", left, right);
            /********************/
            // 判断左侧窗口是否要收缩
            while (window needs shrink) {
                // d 是将移出窗口的字符
                char d = s[left];
                // 左移窗口
                left++;
                // 进行窗口内数据的一系列更新
                ...
            }
        }
    }
    // 其中两处... 表示的更新窗口数据的地方，到时候你直接往里面填就行了。
`

滑动窗口的大致逻辑如下：
int left = 0, right = 0;
for right < s.size() {
// 增大窗口
window.add(s[right]);
right++;
for (window needs shrink) {
// 缩小窗口
window.remove(s[left]);
left++;
}
}

## binary search

二分查找框架
int binarySearch(int[] nums, int target) {
int left = 0, right = ...;
while(...) {
int mid = left + (right -left) / 2;//这样预防溢出
if (nums[mid] == target) {
...
} else if (nums[mid] < target) {
left = ...
} else if (nums[mid] > target) {
right = ...
}
}
return ...;
}
最基本的二分查找算法
因为我们初始化right = nums.length -1
所以决定了我们的「搜索区间」是[left, right]
所以决定了while (left <= right)
同时也决定了left = mid+1 和right = mid-1
因为我们只需找到一个target 的索引即可
所以当nums[mid] == target 时可以立即返回

## recursive method
写递归算法的关键是要明确函数的「定义」是什么，然后相信这个定义，利用这个定义推导最终结果，绝不要跳入递归的细节。
写树相关的算法，简单说就是，先搞清楚当前root 节点「该做什么」以及「什么时候做」，然后根据函数定义递归调用子节点，递归调用会让孩子节点做相同的事情。


# queue and stack

## single direct stack

## single direct queue and sliding window

# LRU
求中位数case 

# 二叉树
// 二叉树的遍历
return
if root==nil{
}
//前序位置
traverse(root.left)
//中序位置
traverse(root.right)
//后续位置
func traverse(root *TreeNode) {
}

// 定义：count(root) 返回以root 为根的树有多少节点
func count(root *TreeNode) int {
// base case
return 0
if root == nil {
}
// 自己加上子树的节点数就是整棵树的节点数
return 1 + count(root.left) + count(root.right)
}

## 构造
// 将整棵树的节点翻转
// base case
return nil
if root == nil {
}
func invertTree(root *TreeNode) *TreeNode {
/**** 前序遍历位置****/
// root 节点需要交换它的左右子节点
tmp := root.left
root.left = root.right
root.right = tmp
// 让左右子节点继续翻转它们的子节点
invertTree(root.left)
invertTree(root.right)
return root
}


## 序列化
// 定义：将以root 为根的树拉平为链表
// base case
return
if root == nil {
}
func flatten(root *TreeNode) {
flatten(root.left)
flatten(root.right)
/**** 后序遍历位置****/
// 1、左右子树已经被拉平成一条链表
left := root.left
right := root.right
// 2、将左子树作为右子树
root.left = nil
root.right = left

// 3、将原先的右子树接到当前右子树的末端
p := root
p = p.right
for p.right != nil {
}
p.right = right
}


## 中序
//94.二叉树的中序遍历,给定一个二叉树的根节点root，返回它的中序遍历。
res:=make([]int,0)
varinorderfunc(node*TreeNode)
return
ifnode==nil{
}
inorder(node.Left)
res=append(res,node.Val)
inorder(node.Right)
inorder=func(node*TreeNode){
}
inorder(root)
returnres
funcinorderTraversal(root*TreeNode)[]int{
}

## 后序
// 102. 二叉树的层序遍历
var ans [][]int
return ans
if root == nil {
}
nextLevel := []*TreeNode{root}
current := nextLevel
nextLevel = nil
var currentVals []int
currentVals = append(currentVals, node.Val)
nextLevel = append(nextLevel, node.Left)
if node.Left != nil {
}
nextLevel = append(nextLevel, node.Right)
if node.Right != nil {
}
for _, node := range current {
}
ans = append(ans, currentVals)
for len(nextLevel) > 0 {
}
func levelOrder(root *TreeNode) [][]int {
return ans
}


## 归并排序
归并排序
void sort(int[] nums, int lo, int hi) {
int mid = (lo + hi) / 2;
sort(nums, lo, mid);
sort(nums, mid + 1, hi);
/****** 后序遍历位置******/
// 合并两个排好序的子数组
merge(nums, lo, mid, hi);
/************************/
}


# 二叉搜索树
// BST二叉搜索树框架：
// 找到目标，做点什么
if root.val == target {
}
func BST(root *TreeNode, target int) {
BST(root.right, target)
if root.val < target {
}
BST(root.left, target)
if root.val > target {
}
}

## 构造

## 后序

## quick sort
快速排序
void sort(int[] nums, int lo, int hi) {
/****** 前序遍历位置******/
// 通过交换元素构建分界点p
int p = partition(nums, lo, hi);
/************************/
sort(nums, lo, p -1);
sort(nums, p + 1, hi);
}


# 图论

##  图论基础
图的遍历框架
Graph graph;
boolean[] visited;
/* 图遍历框架*/
void traverse(Graph graph, int s) {
if (visited[s]) return;
// 经过节点s
visited[s] = true;
for (TreeNode neighbor : graph.neighbors(s))
traverse(neighbor);
// 离开节点s
visited[s] = false;
}

## 拓扑排序

## Union-Find算法

## 最小生成树算法

## Dijkstra算法必会

# DFS&回溯算法
回溯算法就是个多叉树的遍历问题，关键就是在前序遍历和后序遍历的位置做一些操作，算法框架如下：
result = []
def backtrack(路径, 选择列表):
if 满足结束条件:
result.add(路径)
return
for 选择in 选择列表:
做选择
backtrack(路径, 选择列表)
撤销选择
写backtrack 函数时，需要维护走过的「路径」和当前可以做的「选择列表」，当触发「结束条件」时，将「路径」记入结果集。


回溯算法和 DFS 算法的细微差别是：回溯算法是在遍历「树枝」，DFS 算法是在遍历「节点」
来自<https://labuladong.gitee.io/algo/4/31/105/>



## 集合划分

## 子集、排列、组合问题

## 岛屿问题

## 套路框架

# BFS算法


## 套路框架
BFS框架
// 计算从起点start 到终点target 的最近距离
int BFS(Node start, Node target) {
Queue<Node> q; // 核心数据结构
Set<Node> visited; // 避免走回头路
q.offer(start); // 将起点加入队列
visited.add(start);
int step = 0; // 记录扩散的步数
while (q not empty) {
int sz = q.size();
/* 将当前队列中的所有节点向四周扩散*/
for (int i = 0; i < sz; i++) {
Node cur = q.poll();
/* 划重点：这里判断是否到达终点*/
if (cur is target)
return step;
/* 将cur 的相邻节点加入队列*/
for (Node x : cur.adj())
if (x not in visited) {
q.offer(x);
visited.add(x);
}
}
/* 划重点：更新步数在这里*/
step++;
}
}


## 各种智力题

# 动态规划


## 核心原理
动态规划：
明确base case -> 明确「状态」-> 明确「选择」-> 定义dp 数组/函数的含义。
# 初始化base case
dp[0][0][...] = base
# 进行状态转移
for 状态1 in 状态1的所有取值：
for 状态2 in 状态2的所有取值：
for ...
dp[状态1][状态2][...] = 求最值(选择1，选择2...)
千万不要看不起暴力解，动态规划问题最困难的就是写出这个暴力解，即状态转移方程。只要写出暴力解，优化方法无非是用备忘录或者DP table，再无奥妙可言。


## 经典DP

## 背包问题

## 玩游戏（股票买卖、博弈、最小路径和、加权最小路径）

#其他经典算法

## 数学算法
### 素数

### 阶乘

### 缺失与重复的元素

## nSum问题

## 区间问题

## 分治算法与 运算优先级

## 扫描线技巧：安排会议室



