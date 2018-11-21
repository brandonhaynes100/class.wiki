# Binary Trees

## Big-O
#### Binary Tree
Time: O(n) (Insertion & Searching)
Space: O(w) (w=width of tree, Insertion using breadth-first)
#### Binary Search Tree
Time: O(logN) (Insertion & Searching)
Space: O(1) (No new space created

## Depth-first traversals
For Preorder, place the output BEFORE the if statements.

For InOrder, place the output BETWEEN the if statements.

For PostOrder, place the output AFTER both if statements.

### Example:
```
ALGORITHM PreOrder(node)
// INPUT <-- root Node
// OUTPUT <-- preorder output of tree nodes

    OUTPUT <-- node.Value

    if node.LeftChild is not Null
        PreOrder(node.LeftChild)

    if node.RightChild is not NULL
        PreOrder(node.RightChild)
```

## Breadth-first traversals
Requires the use of a queue, which holds and re-enqueues nodes that do not have 2 null children (thus ensuring we see the entirety of a row before moving on to the next row).

### Example:
```
ALGORITHM BreadthFirst(root)
//INPUT <-- root node
// OUTPUT <-- front node of queue to console

    Queue breadth <-- new Queue()
	breadth.Enqueue(root)
		
	while breadth.Peek
	    Node front = breadth.Dequeue()
		OUTPUT <-- front.Value

		if front.LeftChild is not null
			breadth.Enqueue(front.LeftChild)

		if front.RightChild is not NULL
			breadth.Enqueue(front.RightChild)
```
