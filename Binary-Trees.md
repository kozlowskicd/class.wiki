Binary trees are a data structure with nodes that lead to two node below them, one to the left and one to the right.  This is much like a linked list, just with an extra pointer, but once implemented they operate vastly differently.  The tree begins with a root node, with a pointer to the left and right.  Both of those nodes also have left and right pointers, and so on and so forth.

There's some important terminology when dealing with Trees:

As mentioned, the first node in the tree is called the `root` node.

The root node has two `child` nodes, a left and a right.

`Edges` are the link between a node and it's children.

The `height` of the tree is determined by the max number of edges, top to bottom.

Finally a `leaf` is a node one the bottom of the tree that has neither a left or right child.

A variant of this is a Binary search Tree, which is a tree that can perform binary searches on itself to quickly find data.  It is set up nearly identically to a regular Tree, except that the data is sorted in the tree by an index value.  Higher values get filtered to the left, while higher values get filtered to the right.  This allows easy search through the tree.