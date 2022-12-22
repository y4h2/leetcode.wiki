Diameter:
- [543. Diameter of Binary Tree](https://leetcode.com/problems/diameter-of-binary-tree/)
- [1245. Tree Diameter](https://leetcode.com/problems/tree-diameter/)



Insert into BST
- [701. Insert into a Binary Search Tree](https://leetcode.com/problems/insert-into-a-binary-search-tree/)


邻接表  
dfs用root和pre避免环
```py
def dfs(root, pre):
    for child in adjList[root]:
          if child == pre:
              continue
```