A simple heap sort implementation was addedd. 

Actually two steps for heap sort:
1. Build a max heap
2. Heap sort

To build a max heap, use max_heapify procedure to make each parent node larger than its child node. 
From node n/2(the last parent node in the tree) down to node 0, check if current node is larger than its child node, if not, change value with largest node, then recursive the largest node.

To perform heap sort, exchange node 0 with last node, reduce the heap size, then use max_heapify to make node 0 is the largest node in the tree.
