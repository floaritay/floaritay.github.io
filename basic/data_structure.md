# 目录


---
# 数据结构
数据结构主要分为两大类：逻辑结构和物理结构。

逻辑结构描述数据元素之间的抽象关系，与计算机如何实现无关。它主要分为：
- 线性结构： 数据元素之间存在"一对一"的线性关系。如数组、链表、栈、队列。
- 非线性结构： 数据元素之间存在"一对多"或"多对多"的复杂关系。如树、图、集合。

物理结构（又称存储结构）描述数据在计算机内存中的实际存储方式。它主要分为：
- 顺序存储： 把逻辑上相邻的元素存储在物理位置也相邻的存储单元中。如数组。
- 链式存储： 不要求逻辑上相邻的元素在物理位置上也相邻，元素间的逻辑关系通过附加的指针来表示。如链表。

算法的评价标准：时间复杂度与空间复杂度

# 线性结构
- 需要 快速随机访问 和已知数据量时，选择 数组。
- 需要 频繁在任意位置插入或删除 元素，且数据量变化大时，选择 链表。
- 需要实现 "撤销" 功能或 反向处理 顺序时，考虑 栈。
- 需要按 "先来后到" 的顺序处理任务时，使用 队列。

## 数组
基本概念与特点
- 连续存储：数组在内存中占据一块**连续**的空间。
- 固定大小：数组在创建时就需要确定其容量（长度），之后通常不能改变。
- 索引访问：每个元素都有一个唯一的编号，称为**索引**。可以通过索引直接、快速地访问任何一个元素，时间复杂度为 O(1)。

|优点|缺点|
|---|---|
|高速随机访问：通过索引可在常数时间内访问任何元素。	|大小固定：静态数组一旦创建，容量难以改变。|
|内存效率高：连续存储，无需额外空间存储元素间关系。	|插入/删除成本高：在中间插入或删除元素，需要移动大量后续元素以保持连续性。|


## 链表
链表的每个 节点 至少包含两部分：

- 数据域：存储实际的数据值。
- 指针域：存储下一个节点在内存中的地址。

链表主要类型：

- 单向链表：节点只指向下一个节点。
- 双向链表：节点同时指向前一个和后一个节点，可以双向遍历。
- 循环链表：尾节点指向头节点，形成一个环。


|优点|缺点|
|---|---|
|动态大小：无需预先分配固定空间，可以灵活地增长和缩小。	|内存开销：每个节点都需要额外空间存储指针。|
|高效插入/删除：在已知节点位置时，只需修改指针，无需移动大量元素。	|顺序访问：无法像数组一样通过索引直接访问，必须从头开始遍历。|
||缓存不友好：节点在内存中分散存储，不利于CPU缓存预取。|


```python
class Node:
    """定义链表节点类"""
    def __init__(self,data):
        self.data=data
        self.next=None

class LinkList:
    """定义单向链表类"""
    def __init__(self):
        self.head=None # 链表头指针

    def append(self,data):
        """在链表末尾添加节点"""
        new_node=Node(data)
        if self.head is None: # 如果链表为空，新节点成为头节点
            self.head=new_node
            return
        last_node=self.head # 遍历到最后一个节点
        while last_node.next:
            last_node=last_node.next
        last_node.next=new_node

    def prepend(self,data):
        """在链表头部添加节点"""
        new_node=Node(data)
        new_node.next=self.head
        self.head=new_node

    def delete(self,key):
        """删除第一个值为key的节点"""
        cur_node=self.head
        if cur_node and cur_node.data==key: # 如果要删除的是头节点
            self.head=cur_node.next
            return

        pre_node=None # 遍历寻找要删除的节点
        while cur_node and cur_node.data!=key:
            pre_node=cur_node
            cur_node=cur_node.next
        if cur_node is None: # 没找到
            return
        pre_node.next=cur_node.next

    def print_list(self):
        """打印链表所有元素"""
        cur_node = self.head
        while cur_node:
            print(cur_node.data, end=" -> ")
            cur_node = cur_node.next
        print("NULL")

link=LinkList()
link.append(1)
link.append(2)
link.prepend(0)
link.append(3)
link.print_list()
link.delete(2)
link.print_list()
```

    0 -> 1 -> 2 -> 3 -> NULL
    0 -> 1 -> 3 -> NULL
    

## 栈：后进先出


```python
class Stack:
    """使用列表实现栈"""
    def __init__(self):
        self.items=[]

    def push(self,item):
        """入栈"""
        self.items.append(item)
    def pop(self):
        """出栈"""
        if not self.is_empty():
            return self.items.pop()
        return None # 栈为空返回None
    def peek(self):
        """查看栈顶元素"""
        if not self.is_empty():
            return self.items[-1]
        return None
    
    def is_empty(self):
        """栈是否为空"""
        return len(self.items)==0
    def size(self):
        """栈大小"""
        return len(self.items)

# 示例：括号匹配检查
def is_balanced_parentheses(expression):
    """
    检查表达式中的括号是否匹配
    例如: (()) 平衡， (() 不平衡
    """
    stack=Stack()
    matching={')':'(',']':'[','}':'{'}# '右括号':'左括号'
    for char in expression:
        if char in '([{':
            stack.push(char)
        elif char in ')]}':
            if stack.is_empty():# 栈空，说明右括号多了
                return False
            top_char=stack.pop()
            if matching[char]!=top_char:# 检查是否匹配
                return False
    return stack.is_empty()# 循环结束后，栈应为空


# 测试括号匹配
test_cases = ["((1+2)*3)", "({[ ]})", "((())", ")( )"]
for test in test_cases:
    result = "平衡" if is_balanced_parentheses(test) else "不平衡"
    print(f"表达式 '{test}' 的括号是 {result} 的。")
```

    表达式 '((1+2)*3)' 的括号是 平衡 的。
    表达式 '({[ ]})' 的括号是 平衡 的。
    表达式 '((())' 的括号是 不平衡 的。
    表达式 ')( )' 的括号是 不平衡 的。
    

## 队列：先进先出


```python
from collections import deque # 使用Python双端队列，它提供了高效的头部和尾部操作。也可以使用链表实现。
# 原因：list 是动态数组，当队列时，入队快，出队慢（后面所有元素往前挪一格），整体 O(n)。

class Queue:
    def __init__(self):
        self.items=deque()
    def enqueue(self,item):
        self.items.append(item)
    def dequeue(self):
        if self.is_empty():
            return None
        return self.items.popleft()

    def is_empty(self):
        return len(self.items)==0
    def size(self):
        return len(self.items)

printer_queue = Queue()

# 模拟三个打印任务到达
tasks = ["Alice的简历.pdf", "Bob的报告.doc", "Charlie的图表.png"]
for task in tasks:
    printer_queue.enqueue(task)
    print(f"任务 '{task}' 已加入打印队列。")

# 处理打印任务
print("\n开始打印...")
while not printer_queue.is_empty():
    current_task = printer_queue.dequeue()
    print(f"正在打印: {current_task}")
    # 模拟打印耗时
print("所有打印任务已完成。")
```

    任务 'Alice的简历.pdf' 已加入打印队列。
    任务 'Bob的报告.doc' 已加入打印队列。
    任务 'Charlie的图表.png' 已加入打印队列。
    
    开始打印...
    正在打印: Alice的简历.pdf
    正在打印: Bob的报告.doc
    正在打印: Charlie的图表.png
    所有打印任务已完成。
    

# 哈希表
通过哈希函数将键（Key）转换为数组索引，实现快速访问。平均时间复杂度为 O(1)。

哈希表是一种通过键（Key）来直接访问值（Value）的数据结构，利用哈希函数把任意大小的键（比如一个字符串、一个数字或一个对象）转换成一个固定大小的数字，这个数字被称为哈希值或哈希码。

哈希函数特性:
- 确定性:相同输入总是产生相同输出	
- 均匀分布:输出均匀分布在哈希表范围内	
- 高效计算:计算过程简单快速	
- 雪崩效应:输入微小变化导致输出巨大变化

常见哈希函数:

| 类型 | 示例 | 适用场景 |
|---|---|---|
| 除法取余法 | hash = key % table_size | 整数键 |
| 乘法取整法 | hash = floor(key * A % 1 * table_size) | 浮点数键 |
| 数字分析法 | 分析数字的分布规律 | 特定模式数据 |
| 平方取中法 | hash = (key * key) // 10^(n/2) % table_size | 数字键 |
| 字符串哈希 | 逐字符处理 | 字符串键 |

哈希冲突是指两个或更多不同的键，经过哈希函数计算后，得到了相同的数组索引。

冲突解决方法
- 链地址法（Separate Chaining）:不把数据直接放在数组的每个位置，而是在每个数组位置存放一个链表（或其他数据结构，如红黑树）。当发生冲突时，新的键值对就被添加到这个位置的链表中。
- 开放定址法（Open Addressing）:将所有元素都存储在数组本身中。当发生冲突时，它会按照某种探测序列（Probing Sequence）在数组中寻找下一个空闲的位置。

关键指标：负载因子。

负载因子 = 哈希表中已存储的元素数量 / 哈希表数组的总大小
- 负载因子低（如 0.5）： 意味着数组还有很多空位，冲突概率小，操作速度快。
- 负载因子高（如 0.9）： 意味着数组快满了，冲突概率急剧增加，链表变长或探测距离变长，性能下降。

为了保持高性能，当负载因子超过某个阈值（例如 0.75）时，哈希表会进行扩容操作：
1. 创建一个新的、更大的数组（通常是原大小的两倍）。
2. 遍历旧哈希表中的所有键值对。
3. 根据新的数组大小，用哈希函数重新计算每个键的索引，并将其插入到新数组中。

这个过程称为 Rehashing，虽然耗时，但能显著降低负载因子，使哈希表恢复高效。

# 树
- 根节点：树的根部，唯一没有父节点的节点
- 子节点：从某个节点分支出去的节点
- 叶节点：没有子节点的节点，像树叶
- 路径：从一个节点到另一个节点的路线
- 深度：从根节点到该节点的路径长度
- 高度：从该节点到最远叶节点的路径长度

| 结构类型 | 查找效率 | 插入效率 | 删除效率 | 有序性 |
|---|---|---|---|---|
| 数组 | O(n) | O(n) | O(n) | 无 |
| 链表 | O(n) | O(1) | O(1) | 无 |
| 哈希表 | O(1) | O(1) | O(1) | 无 |
| 二叉搜索树 | O(log n) | O(log n) | O(log n) | 有 |

二叉树（Binary Tree）是每个节点最多有两个子节点的树，这两个子节点通常被称为左子节点和右子节点，它是许多强大树结构（如二叉搜索树、堆、AVL 树）的基础。

| 类型    | 特点            | 时间复杂度      | 应用场景    |
| ----- | ------------- | ---------- | ------- |
| 普通二叉树 | 每个节点最多2个子节点   | O(n)       | 表达式树    |
| 满二叉树  | 每个节点都有0或2个子节点 | O(n)       | 霍夫曼编码   |
| 完全二叉树 | 除最后一层外都是满的    | O(n)       | 堆实现     |
| 二叉搜索树 | 左<根<右         | 平均O(log n) | 搜索、排序   |
| 平衡二叉树 | 左右子树高度差≤1     | O(log n)   | 数据库索引   |
| 红黑树   | 带颜色的平衡树       | O(log n)   | Linux内核 |

二叉搜索树操作

| 操作 | 描述 | 时间复杂度 |
|---|---|---|
| 查找 | 根据值查找节点 | 平均O(log n)，最坏O(n) |
| 插入 | 插入新节点 | 平均O(log n)，最坏O(n) |
| 删除 | 删除指定节点 | 平均O(log n)，最坏O(n) |
| 遍历 | 访问所有节点 | O(n) |

二叉树的遍历
- 前序遍历（Pre-order）：根 -> 左 -> 右  
先访问根节点，然后递归地前序遍历左子树，最后递归地前序遍历右子树。  
应用：复制一棵树、获取前缀表达式。

- 中序遍历（In-order）：左 -> 根 -> 右  
先递归地中序遍历左子树，然后访问根节点，最后递归地中序遍历右子树。  
应用：在二叉搜索树中，中序遍历会以升序输出所有值。

- 后序遍历（Post-order）：左 -> 右 -> 根  
先递归地后序遍历左子树，然后递归地后序遍历右子树，最后访问根节点。  
应用：删除一棵树、计算目录大小。

- 层序遍历（Level-order）：按层，从左到右  
从根节点开始，一层一层地访问节点。  
应用：按层级处理数据（如打印组织结构图）。通常使用队列（Queue）辅助实现。

前三种为深度优先，后一种为广度优先

示例：
```md
        1
       / \
      2   3
     / \   \
    4   5   6
```
- 前序：1, 2, 4, 5, 3, 6
- 中序：4, 2, 5, 1, 3, 6
- 后序：4, 5, 2, 6, 3, 1
- 层序：1, 2, 3, 4, 5, 6


```python
class TreeNode:
    def __init__(self,value):
        self.value=value
        self.left=None
        self.right=None

root=TreeNode(1)
node2=TreeNode(2)
node3=TreeNode(3)
node4=TreeNode(4)
node5=TreeNode(5)
node6=TreeNode(6)

root.left=node2
root.right=node3
node2.left=node4
node2.right=node5
node3.right=node6

def preorder_traversal(node:TreeNode):
    """前序遍历：根 -> 左 -> 右"""
    if node is None:
        return
    print(node.value,end=' ')
    preorder_traversal(node.left)
    preorder_traversal(node.right)

def inorder_traversal(node:TreeNode):
    """中序遍历：左 -> 根 -> 右"""
    if node is None:
        return
    inorder_traversal(node.left)
    print(node.value,end=' ')
    inorder_traversal(node.right)

def postorder_traversal(node:TreeNode):
    """后序遍历：左 -> 右 -> 根"""
    if node is None:
        return
    postorder_traversal(node.left)
    postorder_traversal(node.right)
    print(node.value,end=' ')

# preorder_traversal(root)
# inorder_traversal(root)
# postorder_traversal(root)

from collections import deque
def level_order_traversal(node:TreeNode):
    """层序遍历：使用队列"""
    if node is None:
        return
    queue=deque([node])
    while queue:
        cur_node=queue.popleft()
        print(cur_node.value,end=' ')

        if cur_node.left:
            queue.append(cur_node.left)
        if cur_node.right:
            queue.append(cur_node.right)

level_order_traversal(root)
```

    1 2 3 4 5 6 

# 图
| 术语 | 定义 |符号表示 |
|---|---|---|
| 顶点（Vertex） | 图中的基本单元 | V, u, v |
| 边（Edge） | 连接两个顶点的线 | E, (u,v) |
| 度（Degree） | 顶点连接的边数 | deg(v) |
| 路径（Path） | 顶点的序列 | v₁→v₂→…→vₙ |
| 环（Cycle） | 起点和终点相同的路径 | v₁→v₂→…→v₁ |
| 连通图 | 任意两点间都有路径 |  |
| 权重（Weight） | 边的数值属性 | w(u,v) |

| 分类标准 | 类型 | 特点 |
|---|---|---|
| 方向性 | 无向图 | 边没有方向 |
|  | 有向图 | 边有方向 |
| 权重 | 无权图 | 所有边权重相同 |
|  | 有权图 | 边有不同权重 |
| 连通性 | 连通图 | 任意两点可达 |
| | 非连通图 | 存在孤立点 |
| 环 | 无环图 | 没有环路 |
|  | 有环图 | 包含环路 |

表示方法
- 邻接矩阵：二维矩阵，matrix[i][j] 的值表示顶点 i 到顶点 j 的边的情况。
- - 优点：检查任意两个顶点间是否有边非常快（O(1)）。
- - 缺点：占用空间大（O(V^2)），对于边数较少的"稀疏图"浪费空间。
- 邻接表：数组+链表，为每个顶点维护一个列表（链表、数组等），记录与其直接相连的所有顶点（及权重）。
- - 优点：空间效率高（O(V + E)），特别适合稀疏图。能快速找到一个顶点的所有邻居。
- - 缺点：检查任意两个顶点间是否有边较慢（O(degree(V))）。

一个图 G 由两个集合构成：
- 顶点集 V (Vertex Set): 图中所有点的集合。
- 边集 E (Edge Set): 连接这些点的线的集合。一条边由其连接的两个顶点 (u, v) 表示。

图的遍历
- 广度优先搜索（BFS）
- 深度优先搜索（DFS）

最短路径问题
- 迪杰斯特拉算法：适用于权重非负的图。
- 弗洛伊德算法：计算所有顶点对之间的最短路径。

最小生成树：在保证所有顶点连通的前提下，选择总权重最小的边集（例如，为多个村庄铺设成本最低的光纤网络）。
- 普里姆算法
- 克鲁斯卡尔算法

拓扑排序：对有向无环图（DAG）的顶点进行线性排序，使得对于任何有向边 u->v，u 在排序中都排在 v 之前（例如，安排课程的学习顺序）。


```python
# 邻接矩阵
matrix=[[0]*3 for _ in range(3)] # 3个顶点ABC

matrix[0][1]=1 # A连B
matrix[1][0]=1 # 无环图对称

matrix[0][2] = 1
matrix[2][0] = 1

print("邻接矩阵：")
for row in matrix:
    print(row)

# 邻接表
matrix={
    'A':['B','C'],    # A 连接着 B 和 C
    'B': ['A'],       # B 连接着 A
    'C': ['A']        
}
print("邻接表：")
for a,b in matrix.items():
    print(f'{a}:{b}')
```

    邻接矩阵：
    [0, 1, 1]
    [1, 0, 0]
    [1, 0, 0]
    邻接表：
    A:['B', 'C']
    B:['A']
    C:['A']
    

# 贪心算法

# 动态规划
将一个大问题分解为若干个重叠的子问题，并通过保存子问题的解来避免重复计算，从而高效解决原问题。核心是**记住求过的解**。

从定义问题开始，通过分析找到子问题结构，然后用状态和状态转移方程将其形式化，最后通过明确的初始条件和计算顺序得到答案。


```python
# 楼梯有 n 阶，每次可以爬 1 或 2 个台阶。有多少种不同的方法可以爬到楼顶？
# 思考：要到达第 n 级台阶，只能从第 n-1 级跨一步上来，或者从第 n-2 级跨两步上来。
# 所以，到达第 n 级的方法数，就等于到达第 n-1 级的方法数加上到达第 n-2 级的方法数。
# 递归公式： f(n) = f(n-1) + f(n-2) 其中， f(1) = 1, f(2) = 2。

def stairs(n:int)->int:# 递归求解，时间复杂度是指数级的 O(2^n)
    if n<=2:
        return n
    return stairs(n-1)+stairs(n-2) 

print(stairs(5))

def stairs_memo(n: int) -> int: # 时间复杂度降到了 O(n)
    """保存子问题解的递归（自顶向下）"""
    memo=[-1]*(n+1)
    def helper(n:int)->int:
        if n<=2:
            return n
        if memo[n]!=-1:
            return memo[n]
        memo[n]=helper(n-1)+helper(n-2)
        return memo[n]
    return helper(n)

def stairs_dp(n:int)->int:
    """动态规划（自底向上）"""
    if n<=2:
        return n
    dp=[0]*(n+1)
    dp[1]=1
    dp[2]=2
    for i in range(3,n+1):
        dp[i]=dp[i-1]+dp[i-2]
    return dp[n]

def climb_stairs_optimized(n: int) -> int:# 空间复杂度从 O(n) 降到了 O(1)
    if n <= 2:
        return n
    prev, curr = 1, 2  # 对应 dp[1], dp[2]
    for i in range(3, n + 1):
        new_curr = prev + curr
        prev, curr = curr, new_curr
    return curr
```

    8
    

# 排序算法

| 分类维度 | 类别 | 说明 | 典型算法 |
|---|---|---|---|
| 时间复杂度 | O(n²) 级 | 简单直观，但效率较低，适合小规模数据。 | 冒泡排序、选择排序、插入排序 |
|  | O(n log n) 级 | 效率较高，是处理大规模数据的首选。 | 快速排序、归并排序、堆排序 |
| 空间复杂度 | 原地排序 | 排序过程中只使用常数级别的额外空间。 | 冒泡、选择、插入、希尔、堆排序、快速排序 |
|  | 非原地排序 | 排序过程中需要借助与数据规模相当的额外空间。 | 归并排序、计数排序、桶排序、基数排序 |
| 稳定性 | 稳定排序 | 相等元素的相对顺序在排序后保持不变。 | 冒泡、插入、归并、计数、桶、基数排序 |
|  | 不稳定排序 | 相等元素的相对顺序在排序后可能改变。 | 选择、希尔、堆、快速排序 |

## 冒泡排序


```python
def bubble_sort(arr):
    """
    冒泡排序算法
    时间复杂度：最好情况 O(n)（已有序时，可通过优化实现），最坏和平均情况 O(n²)。
    空间复杂度：O(1)，是原地排序。
    稳定性：稳定。
    """
    n=len(arr)# 外层循环：控制总共需要几轮"冒泡"
    for i in range(n-1):
        swapped=False
        for j in range(n-1-i):# 每一轮后，最后 i+1 个元素是已排好的，所以范围是 n-1-i
            if arr[j]>arr[j+1]:
                arr[j],arr[j+1]=arr[j+1],arr[j]
                swapped=True
        if not swapped:# 如果本轮一次交换都没发生，说明列表已完全有序，提前结束
            break
    return arr

test_arr=[55,12,63,47,86,22,5,23,90]
print(bubble_sort(test_arr))
```

    [5, 12, 22, 23, 47, 55, 63, 86, 90]
    

## 选择排序


```python
def selection_sort(arr):
    """
    选择排序 (升序)
    时间复杂度：始终为 O(n²)，因为无论数据是否有序，都需要进行完整的比较。
    空间复杂度：O(1)，原地排序。
    稳定性：不稳定。例如序列 [5, 8, 5, 2, 9]，第一轮会将第一个 5 和 2 交换，破坏了两个 5 原有的顺序。
    """
    n=len(arr)
    for i in range(n):
        min_index=i
        for j in range(i+1,n):
            if arr[min_index]>arr[j]:
                min_index=j
        arr[i],arr[min_index]=arr[min_index],arr[i]
    return arr

test_arr=[55,12,63,47,86,22,5,23,90]
print(selection_sort(test_arr))
```

    [5, 12, 22, 23, 47, 55, 63, 86, 90]
    

## 插入排序


```python
def insertion_sort(arr):
    """
    插入排序 (升序)
    时间复杂度：最好情况 O(n)（已有序），最坏和平均情况 O(n²)。
    空间复杂度：O(1)，原地排序。
    稳定性：稳定。
    """
    n=len(arr)
    for i in range(1,n):# 第一个元素默认已排序
        key=arr[i] # 待插入的元素
        j=i-1 # # 已排序序列的最后一个元素的索引
        while j>=0 and key<arr[j]: # 从后向前扫描已排序序列
            arr[j+1]=arr[j] # 将大于 key 的元素向后移动一位
            j-=1
        arr[j+1]=key # 插入
    return arr

test_arr=[55,12,63,47,86,22,5,23,90]
print(insertion_sort(test_arr))
```

    [5, 12, 22, 23, 47, 55, 63, 86, 90]
    

## 快速排序


```python
def quick_sort(arr):
    """
    快速排序 (升序) - 主函数
    时间复杂度：平均情况 O(n log n)，最坏情况 O(n²)（当数组已有序或逆序，且基准选择不当时）。通过随机选择基准或"三数取中"法可以极大避免最坏情况。
    空间复杂度：平均 O(log n)（递归调用栈），最坏 O(n)。
    稳定性：不稳定。
    """
    def _quick_sort(arr, low, high):
        if low < high:
            pi = partition(arr, low, high)
            _quick_sort(arr, low, pi - 1) # 递归排左半
            _quick_sort(arr, pi + 1, high) # 递归排右半

    def partition(arr, low, high):
        """
        分区函数，选择最后一个元素作为基准(pivot)
        :return: 基准元素的最终正确位置索引
        """
        pivot = arr[high]  # 选择最后一个元素为基准
        i = low - 1        # 指向小于基准的子数组的末尾
        for j in range(low, high):
            if arr[j] <= pivot: # 如果当前元素小于或等于基准
                i += 1
                arr[i], arr[j] = arr[j], arr[i] # 交换
        arr[i + 1], arr[high] = arr[high], arr[i + 1] # 将基准元素放到正确的位置（i+1）
        return i + 1

    _quick_sort(arr, 0, len(arr) - 1)
    return arr

test_arr=[55,12,63,47,86,22,5,23,90]
print(quick_sort(test_arr))
```

    [5, 12, 22, 23, 47, 55, 63, 86, 90]
    

## 归并排序


```python
def merge_sort(arr):
    """
    归并排序 (升序) - 主函数
    时间复杂度：最好、最坏、平均情况均为 O(n log n)。性能非常稳定。
    空间复杂度：O(n)，需要与原始数组等大的额外空间来合并。
    稳定性：稳定。
    """
    if len(arr) > 1:
        mid = len(arr) // 2  # 找到中间点，分割数组
        left_half = arr[:mid]
        right_half = arr[mid:]

        # 递归调用对左右两半进行排序
        merge_sort(left_half)
        merge_sort(right_half)

        # 合并两个已排序的子数组
        i = j = k = 0
        # 比较左右子数组的元素，将较小的放入原数组
        while i < len(left_half) and j < len(right_half):
            if left_half[i] < right_half[j]:
                arr[k] = left_half[i]
                i += 1
            else:
                arr[k] = right_half[j]
                j += 1
            k += 1

        # 检查是否有剩余元素（左半部分或右半部分）
        while i < len(left_half):
            arr[k] = left_half[i]
            i += 1
            k += 1
        while j < len(right_half):
            arr[k] = right_half[j]
            j += 1
            k += 1
    return arr
```

## 堆排序


```python
def heap_sort(arr):
    """
    堆排序 (升序) - 使用最大堆
    时间复杂度：最好、最坏、平均情况均为 O(n log n)。
    空间复杂度：O(1)，原地排序。
    稳定性：不稳定。
    """
    n = len(arr)

    # 步骤1：构建最大堆。从最后一个非叶子节点开始向上调整
    # 最后一个非叶子节点的索引 = n//2 - 1
    for i in range(n // 2 - 1, -1, -1):
        heapify(arr, n, i)

    # 步骤2 & 3：逐个提取堆顶元素（最大值）并调整堆
    for i in range(n - 1, 0, -1):
        # 将当前堆顶（最大值）与末尾元素交换
        arr[i], arr[0] = arr[0], arr[i]
        # 调整剩余元素，使其重新成为最大堆，堆大小变为 i
        heapify(arr, i, 0)
    return arr

def heapify(arr, n, i):
    """
    调整以 i 为根的子树，使其成为最大堆
    :param arr: 堆数组
    :param n: 堆的当前大小
    :param i: 当前根节点的索引
    """
    largest = i         # 初始化最大值为根
    left = 2 * i + 1    # 左子节点索引
    right = 2 * i + 2   # 右子节点索引

    # 如果左子节点存在且大于根
    if left < n and arr[left] > arr[largest]:
        largest = left
    # 如果右子节点存在且大于当前最大值
    if right < n and arr[right] > arr[largest]:
        largest = right
    # 如果最大值不是根，则交换并递归调整被破坏的子堆
    if largest != i:
        arr[i], arr[largest] = arr[largest], arr[i]
        heapify(arr, n, largest)
```

# 其他排序与变体

# 堆
- 堆中某个节点的值总是不大于或不小于其父节点的值。可以快速取出最大或最小元素。
- 堆总是一棵完全二叉树。

**二叉堆**是一颗完全二叉树，且堆中某个节点的值总是不大于其父节点的值，该完全二叉树的深度为 k，除第 k 层外，其它各层的结点数都达到最大个数，第k 层所有的结点都连续集中在最左边。其中堆的根节点最大称为最大堆。

堆通常用**数组**直接存储，无需指针。节点 i 的索引关系：
- 左子节点：2i+1
- 右子节点：2i+2
- 父节点：(i-1)//2
- 最后一个非叶子节点：n//2-1

按大小关系分为：
- 最大堆：父节点 >= 子节点，堆顶（索引 0）是最大值。
- 最小堆：父节点 <= 子节点，堆顶是最小值。

常见应用：优先队列、堆排序、求 Top-K 元素、求中位数（对顶双堆）。

操作：

shift up:向最大堆中**添加元素**时的调整过程（上浮）：

1. 把新元素放到数组末尾（即完全二叉树最后一个位置）。
2. 与父节点比较：若比父节点大，与父节点交换。
3. 重复第 2 步，直到当前节点不大于父节点（或已成为根节点）。

每上升一层是一次 O(1) 的比较交换，树高为 O(log n)，因此插入的时间复杂度为 **O(log n)**。

shift down：从最大堆中**取出堆顶元素**后的调整过程（下沉）：

1. 把堆的**最后一个元素**放到堆顶（填补被取走的根）。
2. 与**较大的子节点**比较：若比该子节点小，与之交换。必须选较大的子节点，才能保证交换后子树仍满足堆性质。
3. 重复第 2 步，直到当前节点不小于两个子节点（或已成为叶节点）。

取出堆顶的时间复杂度同样为 **O(log n)**。建堆时也可以对所有非叶子节点自底向上执行 shift up 调整（或自顶向下反复 shift down），总代价为 **O(n)**。


```python
class MaxHeap:
    """最大堆：用数组实现的完全二叉树，父节点的值 >= 子节点的值
    索引关系：节点 i 的左子节点 = 2i+1，右子节点 = 2i+2，父节点 = (i-1)//2
    堆顶（索引 0）始终是最大值
    """
    def __init__(self,arr=None):
        if arr == None: 
            self.heap=[] # 底层数组
        else:
            self.heap=arr.copy()
            self.build_heap() # 从已有数组建堆

    def peek(self):
        """查看堆顶（最大值），时间复杂度 O(1)"""
        return self.heap[0] if self.heap else None

    def add(self,value):
        """插入元素：先放到数组末尾，再上浮到正确位置
        时间复杂度：O(log n)
        """
        self.heap.append(value)
        self._shift_up(len(self.heap)-1)

    def _shift_up(self,i):
        """上浮（shift up）：与父节点比较，比父节点大就交换，循环直到恢复堆性质"""
        while i>0:
            parent=(i-1)//2
            if self.heap[i]<=self.heap[parent]: # 父 >= 子，堆性质已满足
                break
            self.heap[i],self.heap[parent]=self.heap[parent],self.heap[i]
            i=parent # 继续向上检查

    def extract_max(self):
        """取出堆顶（最大值）：用末尾元素顶替堆顶，再下沉到正确位置
        时间复杂度：O(log n)
        下沉（shift down）过程见下一节
        """
        if not self.heap:
            return None
        maximum=self.heap[0] # 堆顶即最大值
        last=self.heap.pop() # 末尾元素挪去填补堆顶
        if self.heap:
            self.heap[0]=last
            self._shift_down(0)
        return maximum

    def _shift_down(self,i):
        """下沉（shift down）：与较大的子节点比较，比子节点小就交换，循环直到恢复堆性质"""
        n=len(self.heap)
        while True:
            largest=i
            left=2*i+1
            right=2*i+2
            if left<n and self.heap[left]>self.heap[largest]:
                largest=left
            if right<n and self.heap[right]>self.heap[largest]:
                largest=right
            if largest==i: # 不小于两个子节点，堆性质已满足
                break
            self.heap[i],self.heap[largest]=self.heap[largest],self.heap[i]
            i=largest # 继续向下检查

    def build_heap(self):
        """建堆：从最后一个非叶子节点向前执行heapify"""
        n=len(self.heap)
        id=n//2-1 # 最后一个非叶子节点的下标
        for i in range(id,-1,-1):
            self._heapify(i)

    def _heapify(self,i):
        n=len(self.heap)-1 
        largest=i
        left=2*i+1
        right=2*i+2
        if left<=n and self.heap[left] > self.heap[largest]: # 判断左孩子是否存在，并且值比原来大
            largest = left
        if right<=n and self.heap[right] > self.heap[largest]: # 判断右孩子是否存在，并且三个值中最大
            largest = right
        if largest != i: # 如果最大值不是根节点
            self.heap[largest],self.heap[i]=self.heap[i], self.heap[largest] 
            self._heapify(largest) # 递归

# 演示上浮：依次插入，观察堆数组的变化
h=MaxHeap()
for v in [3,1,8,5,2]:
    h.add(v)
    print(f'插入 {v} 后: {h.heap}')

# 演示下沉：不断取出堆顶，观察堆数组的变化（MaxHeap 类定义见上一节）
while h.heap:
    top=h.extract_max()
    print(f'取出 {top}，剩余堆: {h.heap}')
```

    插入 3 后: [3]
    插入 1 后: [3, 1]
    插入 8 后: [8, 1, 3]
    插入 5 后: [8, 5, 3, 1]
    插入 2 后: [8, 5, 3, 1, 2]
    取出 8，剩余堆: [5, 2, 3, 1]
    取出 5，剩余堆: [3, 2, 1]
    取出 3，剩余堆: [2, 1]
    取出 2，剩余堆: [1]
    取出 1，剩余堆: []
    

## 堆排序
**Heapify（建堆）**：把无序数组原地调整成最大堆。从最后一个非叶子节点（索引 n//2 - 1）开始，自底向上对每个节点执行 shift down。单次调整最坏 O(log n)，但越靠近叶子的节点调整代价越低，整体建堆只需 **O(n)** —— 优于"逐个插入"建堆的 O(n log n)。

以 `[4, 10, 3, 5, 1]` 为例：Heapify 后得到 `[10, 5, 3, 4, 1]`。


```python
arr=[4,10,3,5,1]
h=MaxHeap(arr)
print(h.heap)
```

    [10, 5, 3, 4, 1]
    

## 索引堆

# 二叉搜索树
- 若它的左子树不为空，左子树上所有节点的值都小于它的根节点。
- 若它的右子树不为空，右子树上所有的节点的值都大于它的根节点。

平均时间的时间复杂度为 O(log n)，最差情况为 O(n)。二分搜索树与堆不同，不一定是完全二叉树，底层不容易直接用数组表示故采用链表来实现二分搜索树。


```python
from collections import deque

class TreeNode:
    def __init__(self,value):
        self.value=value
        self.left=None
        self.right=None

class BST:
    def __init__(self):
        self.root=None

    def insert(self,value):
        def _insert(node:TreeNode,value):
            if node is None:
                return TreeNode(value)
            elif value<node.value:
                node.left = _insert(node.left,value)
            elif value>node.value:
                node.right = _insert(node.right,value)
            # val == node.val: 重复，直接返回，不插入
            return node
        self.root=_insert(self.root,value)

    def search(self, value):
        """查找值，存在返回True，不存在False"""
        def _search(node:TreeNode,value):
            if node is None:
                return False
            if node.value==value:
                return True
            elif node.value>value:
                return _search(node.left,value)
            elif node.value<value:
                return _search(node.right,value)
        return _search(self.root,value)

    def delete(self, value):
        """删除节点，三种情况：叶子、单孩子、双孩子（找右子树最小值替换）"""
        def _delete(node:TreeNode, value):
            if node is None:
                return None
            # 找到待删除节点
            if value < node.value:
                node.left = _delete(node.left, value)
            elif value > node.value:
                node.right = _delete(node.right, value)
            else:
                # 情况1：叶子节点，直接删
                if node.left is None and node.right is None:
                    return None
                # 情况2：只有一个子节点
                elif node.left is None:
                    return node.right
                elif node.right is None:
                    return node.left
                # 情况3：左右都有孩子
                # 找右子树最小节点
                min_node = self._get_min(node.right)
                node.value = min_node.value
                # 删除右子树里的那个最小值节点
                node.right = _delete(node.right, min_node.value)
            return node
        self.root = _delete(self.root, value)

    def _get_min(self, node:TreeNode):
        """获取以node为根的BST的最小值节点"""
        while node.left is not None:
            node = node.left
        return node

    def get_min(self):
        """查找最小值：递归左子树"""
        if self.root is None:
            return None
        return self._get_min(self.root).value

    def inorder(self):
        """中序遍历，左-根-右，BST中序遍历结果一定是升序"""
        res=[]
        def _inorder(node:TreeNode):
            if node is None:
                return
            _inorder(node.left)
            # print(node.value,end=' ')
            res.append(node.value)
            _inorder(node.right)
        _inorder(self.root)
        return res

    def preorder(self):
        """前序遍历"""
        res=[]
        def _preorder(node:TreeNode):
            if node is None:
                return
            # print(node.value,end=' ')
            res.append(node.value)
            _preorder(node.left)
            _preorder(node.right)
        _preorder(self.root)
        return res

    def postorder(self):
        """后序遍历"""
        res=[]
        def _postorder(node:TreeNode):
            if node is None:
                return
            _postorder(node.left)
            _postorder(node.right)
            # print(node.value,end=' ')
            res.append(node.value)
        _postorder(self.root)
        return res

    def level_order(self):
        """层序遍历"""
        res=[]
        if self.root is None:
            return
        queue=deque([self.root])
        while queue:
            node=queue.popleft()
            # print(node.value,end=' ')
            res.append(node.value)
            if node.left:
                queue.append(node.left)
            if node.right:
                queue.append(node.right)
        return res

    def level_order_group(self):
        """层序遍历，二维数组，每层单独一组"""
        res=[]
        if self.root is None:
            return res
        queue=deque([self.root])
        while queue:
            level=[]
            for _ in range(len(queue)):  
                node=queue.popleft()
                level.append(node.value)
                if node.left:
                    queue.append(node.left)
                if node.right:
                    queue.append(node.right)
            res.append(level)
        return res

        
bst = BST()
for num in [5,3,7,2,4,6,8]:
    bst.insert(num)

print("中序遍历(升序):", bst.inorder()) # [2,3,4,5,6,7,8]
print("查找4：", bst.search(4)) # True
print("查找9：", bst.search(9)) # False

bst.delete(5)
print("删除5后层序：", bst.level_order_group()) # [6, 3, 7, 2, 4, 8]
print(f"最小值：{bst.get_min()}")
```

    中序遍历(升序): [2, 3, 4, 5, 6, 7, 8]
    查找4： True
    查找9： False
    删除5后层序： [[6], [3, 7], [2, 4, 8]]
    最小值：2
    

# 并查集
并查集是一种树型的数据结构，用于处理一些不相交集合的合并及查询问题。

并查集的思想是用一个数组表示了整片森林（parent），树的根节点唯一标识了一个集合，我们只要找到了某个元素的的树根，就能确定它在哪个集合里。

适用：有 N 个元素的集合应用问题中，通常是在开始时让每个元素构成一个单元素的集合，然后按一定顺序将属于同一组的元素所在的集合合并，其间要反复查找一个元素在哪个集合中。这个过程看似并不复杂，但数据量极大，若用其他的数据结构来描述的话，往往在空间上过大，也无法在短时间内计算出结果，所以只能用并查集来处理。

parent：记录每个节点的父节点是谁  
rank：只对根节点有效，记录这棵树的高度  
如果 parent[x] == x → x 是这棵树的根节点  
如果 parent[x] != x → x 有父节点，需要继续往上找，直到找到根


```python
class DSU:
    def __init__(self,size):
        self.parent=list(range(size)) # 初始时每个元素自成一个集合，自己是根。
        self.rank=[0]*size # 所有树初始高度都是 0。

    def find(self,x):
        # 路径压缩：递归写法(把节点直接连到根，缩短查找路径)
        if self.parent[x] != x: # 不是根节点
            self.parent[x] = self.find(self.parent[x])
        return self.parent[x]
    def union(self,x,y):
        x_root=self.find(x)
        y_root=self.find(y)
        if x_root ==y_root: # 已经属于同一集合，不用合并
            return False
        if self.rank[x_root]<self.rank[y_root]:# 矮树挂到高树下面
            self.parent[x_root]=y_root
        else:
            self.parent[y_root]=x_root
            if self.rank[x_root]==self.rank[y_root]:
                self.rank[x_root]+=1
        return True
    def is_connected(self,x,y):
        return self.find(x)==self.find(y)


dsu = DSU(5)
# 初始：
# id=      [0, 1, 2, 3, 4]
# parent = [0, 1, 2, 3, 4]
# rank = [0, 0, 0, 0, 0]
# 集合：{0}, {1}, {2}, {3}, {4}
dsu.union(0, 1)
dsu.union(1, 2)
print(dsu.is_connected(0, 2))  # True
print(dsu.is_connected(0, 3))  # False
dsu.union(2, 3)
print(dsu.is_connected(0, 3))  # True
```

    True
    False
    True
    

# 图论
图的连通性：在一个无向图 G 中，若从顶点 i 到顶点 j 有路径相连，则称 i 和 j 是连通的。如果 G 是有向图，那么连接i和j的路径中所有的边都必须同向。如果图中任意两点都是连通的，那么图被称作连通图。如果此图是有向图，则称为强连通图（注意：需要双向都有路径）。

完全图：完全是一个简单的无向图，其中每对不同的顶点之间都恰连有一条边相连。

自环边：一条边的起点终点是一个点。

平行边：两个顶点之间存在多条边相连接。

表示方式：
- 邻接表适合表示稀疏图 (Sparse Graph)
- 邻接矩阵适合表示稠密图 (Dense Graph)

遍历：
- 深度优先：  
首先以一个未被访问过的顶点作为起始顶点，沿当前顶点的边走到未访问过的顶点。当没有未访问过的顶点时，则回到上一个顶点，继续试探别的顶点，直至所有的顶点都被访问过。深度优先遍历可以用来求连通分量或实现寻路。
- 广度优先：  
从某个顶点 v 出发，首先访问这个结点，并将其标记为已访问过，然后顺序访问结点v的所有未被访问的邻接点 {vi,..,vj} ，并将其标记为已访问过，然后将 {vi,...,vj} 中的每一个节点重复节点v的访问方法，直到所有结点都被访问完为止。

无向图 G 的一个极大连通子图称为 G 的一个连通分量（或连通分支）。连通图只有一个连通分量，即其自身；非连通的无向图有多个连通分量。连通分量与连通分量之间没有任何边相连。


```python
# 无权图邻接表
class GraphAdjList:
    def __init__(self):
        self.adj={}

    def add_vertex(self,v):
        if v not in self.adj:
            self.adj[v]=[]

    def add_edge(self,v1,v2):
        self.add_vertex(v1)
        self.add_vertex(v2)
        self.adj[v1].append(v2)
        self.adj[v2].append(v1)

    # 有权图
    # def add_edge(self, v1, v2, weight):
    #     self.add_vertex(v1)
    #     self.add_vertex(v2)
    #     self.adj[v1].append((v2, weight))
    #     self.adj[v2].append((v1, weight))

    def remove_vertex(self,v):
        if v in self.adj:# 遍历所有邻居，把v从邻居列表移除
            for neighbor in self.adj[v]:
                self.adj[neighbor].remove(v)
            del self.adj[v]

    def remove_edge(self,v1,v2):
        if v1 in self.adj and v2 in self.adj:
            self.adj[v1].remove[v2]
            self.adj[v2].remove[v1]

    def print_graph(self):
        for vertex in self.adj:
            print(f"{vertex}: {self.adj[vertex]}")

    # DFS 深度优先
    def dfs(self, start):
        visited = set()
        def dfs_helper(node):
            visited.add(node)
            print(node, end=" ")
            for neighbor in self.adj[node]:
                if neighbor not in visited:
                    dfs_helper(neighbor)
        dfs_helper(start)
        print()

    # BFS 广度优先（队列）
    def bfs(self, start):
        from collections import deque
        visited = set()
        q = deque([start])
        visited.add(start)
        while q:
            node = q.popleft()
            print(node, end=" ")
            for neighbor in self.adj[node]:
                if neighbor not in visited:
                    visited.add(neighbor)
                    q.append(neighbor)
        print()

g= GraphAdjList()
g.add_edge(0, 1)
g.add_edge(0, 2)
g.add_edge(1, 3)
g.add_edge(2, 3)
g.print_graph()
print("DFS:")
g.dfs(0)
print("BFS:")
g.bfs(0)

# 邻接矩阵就用二维列表
```

    0: [1, 2]
    1: [0, 3]
    2: [0, 3]
    3: [1, 2]
    DFS:
    0 1 3 2 
    BFS:
    0 1 2 3 
    
