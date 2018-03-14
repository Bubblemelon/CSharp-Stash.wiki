##### Contents:

- [Arrays](https://github.com/Bubblemelon/algorithms/wiki/Data-Structures#arrays)  
- [Binary Trees](https://github.com/Bubblemelon/algorithms/wiki/Data-Structures#binary-trees)     
- [Enums](https://github.com/Bubblemelon/algorithms/wiki/Data-Structures#enums)  
- [Hash Tables](https://github.com/Bubblemelon/algorithms/wiki/Data-Structures#hash-tables)    
- [Structs](https://github.com/Bubblemelon/algorithms/wiki/Data-Structures#structs)

### [Arrays](https://github.com/Bubblemelon/algorithms/wiki/Data-Structures#arrays)  

-----

### [Binary Trees](https://github.com/Bubblemelon/algorithms/wiki/Data-Structures#binary-trees)

🌳Trees:  

`Composed of a collection of nodes, where each node has some associated data and a set of children.`


**Properties of all Trees:**

1. There is precisely one root.
2. All nodes except the root have precisely one parent.
3. There are no cycles:   
    Starting at any given node, there is no path that can take you back to the starting node. The first two properties, (1) and (2) guarantee that no cycles exist.  

🌱 **Tree's root** (simply the root): The single node that contains no parent i.e. the bottom of the tree, which starts from the top because it is upside down.  

👥 **Children Nodes**: Nodes that appear immediately beneath a node itself.

👤**Parent Node**: The node immediately above it. A tree's root is the single node that contains no parent.  

<br/>
<br/>

<p> &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; <b>Binary Tree Image</b></p>
<img src="https://www.tutorialspoint.com/data_structures_algorithms/images/binary_tree.jpg" alt="Binary Tree Picture">

```
Root Node: A

*Internal Nodes: D B E C

Leaf Nodes: H I J F G

Number of Nodes: 10
```
**\*Internal Nodes**: are nodes that have one or two children, **except the root**.

<br/>
0️⃣1️⃣🌳 Binary Tree:

A special kind of tree, one in where all nodes have [at most] two children.   

For any given node in a binary tree, the _first child_ is referred to as the **left child**, while the _second child_ is referred to as the **right child**.

```
Node B's Left Child is: D (1st Child)

Node B's Right Child is: E (2nd Child)
```

Notice that a node doesn't need to have both a left child and right child:
1. Nodes can have one child
2. Nodes can have no children

```
Number of node children allowed: 0 <= child <= 2

Nodes with 2 children (the maximum number of children): A B C D

Nodes with 1 child: E

Nodes with NO children (also known as leaf nodes): H I J F G
```

#### About the Files:

<table style="width:100%">
  <tr>
    <td colspan="2" align="center"><code><a href="https://github.com/Bubblemelon/CSharp-Stash/blob/master/Data%20Structures/Trees/Node.cs">Node<T></a></code> Class
    </td>
  </tr>
  <tr>
    <td colspan="2" align="left">  
      A base class that can be extended to meet the needs of a binary tree
      node through inheritance.
      <br/>
      In other words, this class creates Nodes that are not specific to Binary Tree Nodes.
      <br/>
      <br/>
      More about this class:
      <br/>
      1. A Generic class, allows during develop-time the type of data to store in the node.
      <br/>
      2. Made to represent a node in a general tree.
      <br/>
      3. Nodes from this class can have an arbitrary number of children.
      <br/>
      4. This class contains a NodeList instance, which represents the node's children.
    </td>
  </tr>
  <tr>
    <td rowspan="2" nowrap><code>bubblesorting( int[] numbers )</code></td>
    <td align="left">
        This function takes an array of unsorted integers.  
        <br/>
        Prints the sorted array in ascending order.
        <br/>
        <br/>
        For a descending order refer to <a href="https://github.com/Bubblemelon/Ruby-Stuff/blob/master/ruby%20practice/bubblesort.rb">bubblesort.rb</a>
    </td>
  </tr>
  <tr>
    <td>
    <b>The Recipe:</b>
    <br/>
    <br/>
    This algorithm compares two elements at a time (index[0] is compared with index[1] and then index[1] is compared with index[2] and so forth) as it moves to the end of the array.
    <br/>
    <br/>
    The smaller element is moved the left side of the larger element (swaps places). This keeps iterating until there are no more swaps.
    <br/>
    <br/>
    <a href="https://www.youtube.com/watch?v=HJynyWnpf-o">Bubble Sort Video</a>
    </td>
  </tr>
</table>

Reference:   
[Part 3: Binary Trees & BTS(s)] (https://msdn.microsoft.com/en-us/library/ms379572(v=vs.80).aspx)  

-----
### [Enums](https://github.com/Bubblemelon/algorithms/wiki/Data-Structures#enums)

-----
### [Hash Tables](https://github.com/Bubblemelon/algorithms/wiki/Data-Structures#hash-tables)

`A data structure which implements an associative array abstract data type, a structure that can map keys to values e.g. like an ArrayList.`  

Hash indices are computed from a hash function.  

.NET Framework Base Class Library includes an implementation of a hash table in the Hashtable class.  

**To Add an Item onto the Hash Table:**  

1. Provide the index at which the item will be stored. (The Unique Key)  
2. Provide the item. (The Value)  
3. Both Key and Value can be any type.  

**To Retrieve an Item from the Hash Table:**  

Index the Hash Table by the key, just like indexing an array by an ordinal value.  

### [Structs](https://github.com/Bubblemelon/algorithms/wiki/Data-Structures#structs)
