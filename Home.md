
# EX3

In the **first part** of the task we had to implement **GraphInterface**. In the **second part** of the task we would implement **GraphAlgoInterface**. In the **third part** of the task we were asked to compare the code we wrote in Python, java and compare with NetworkX in certain algorithms such as : **shortest_path** ,**connected_components** and  **connected_component**.
 


## Functions:
**shortest_path**- we implemented the function by the **Dijkstra** algorithm that we learned in the lecture. The algorithm goes through all the nodes in the graph, and solves the problem of finding the "cheapest" route from a source node to a target node in a weighted graph. The algorithm works like this: at first all the nodes are marked as not visited, and their distance is defined as infinity, except for the first node whose distance will be set to 0. Then we go over all the out neighbors of that node and update their weight, and insert them to a queue. Then, one by one, we take out a node from the queue which has the minimum weight, and check for the node's neighbors. **we always update the weight to be the cheapest weight.** The algorithm is over when we finished going through all the nodes in the queue.

**connected_component**  -
The purpose of the function is to find the strongly connected component (SCC) of which the id1 node is a part.
We implemented the function using the DFS algorithm (the algorithm studied in the lecture). We know that if we were able to go through the whole graph it means that it was possible to get from any other vertex to any other vertex and therefore the graph is strongly connected. For the function we performed two external functions of DFS, one of the algorithm in its normal form and one that turns the algorithm in the opposite direction.
We then checked if we got in both lists of visited 1 and visited 2 if in both was true. The nodes that came out true in both lists means that we were able to go through all the vertices belonging to the same given binding element. So we added the same vertices to the list **component** that contains on the binding elements of that vertex.
We implemented the DFS implementation using a stack rather than a recursive form so that we would not reach maximum recursion depth on the runtime stack.

**connected_components**-The purpose of the function is to find all the Strongly Connected Component (SCC) in the graph.
We made a list that contains all the vertices of the graph, and in addition we made another list that will contain all the connected components.
We then examined specific cases:
If the vertex has only an inward edge or only an outward edge - We knew right away that it is a connected component in itself, and therefore marked as a connected component.
there for we save  the unnecessary passage over the vertices in the graph.
To find all the connected components, we sent each a vertex from the list of vertices to the previous function (`connected_component`- which checks all the connected components of a specific vertex).
We went through the entire returned list, deleted the vertices of the connected components from the list of vertices, and added them to the list containing all the connected components.
 We delete the vertices we have already found from the list because we know they are a component alone, there for we saved unnecessary passage over vertices that we know that don't belong to the same component once again.

**For the third part** for the comparison of the functions, we used the graphs attached for us. For each such graph we did the same test in the different languages (Python, java and NetworkX). And we checked time comparison and presented the results we got in  table and  graph.




## Comparison results:
**Computer** specifications:
**Processor**= i7 
**Core**= 4
**Logical processors**= 8
**RAM**= 16GB 


### **Notes: The graphs on which the comparison was made are the graphs from the first zip that came up on 6.1 (approved by practitioner Shai)**

### **G_10_80_0**
| | networkX | java | Python |
| -- | -- | -- | -- |
|shortest_path | 00:00:00 | 00:00:00 | 00:00:00 |
| connected_components | 00:00:00 | 00:00:00.001 | 00:00:00 |
| connected_component | | 00:00:00.001 | 00:00:00 |

<img width="600" src="https://github.com/liron-taub/Ex3-OOP/blob/main/data/G_10_80_0.png?raw=true">


### **G_100_800_0**
| | networkX | java | Python |
| -- | -- | -- | -- |
|shortest_path | 00:00:00 | 00:00:00.004 | 00:00:00.001003|
|connected_components|00:00:00|00:00:00.003|00:00:00.000997|
|connected_component| |00:00:00.004|00:00:00.003|

<img width="600" src="https://github.com/liron-taub/Ex3-OOP/blob/main/data/G_100_800_0.png?raw=true">


### **G_1000_8000_0**
| | networkX | java | Python |
| -- | -- | -- | -- |
|shortest_path|00:00:00|00:00:00.029|00:00:00.078998|
|connected_components|00:00:00|00:00:00.031|00:00:00.007001|
|connected_component| |00:00:00.047|00:00:00.006981|

<img width="600" src="https://github.com/liron-taub/Ex3-OOP/blob/main/data/G_1000_8000_0.png?raw=true">

### **G_10000_80000_0**
| | networkX | java | Python |
| -- | -- | -- | -- |
|shortest_path|00:00:00|00:00:00.247|00:00:07.554305|
|connected_components|00:00:00|00:00:00.186|00:00:00.138925|
|connected_component| |00:00:00.233|00:00:00.144003|

<img width="600" src="https://github.com/liron-taub/Ex3-OOP/blob/main/data/G_10000_80000_0.png?raw=true">

### **G_20000_160000_0**
| | networkX | java | Python |
| -- | -- | -- | -- |
|shortest_path|00:00:00|00:00:00.78|00:00:40.320717|
|connected_components|00:00:00|00:00:00.0348|00:00:00.340999|
|connected_component| |00:00:00.388|00:00:00.315047|

<img width="600" src="https://github.com/liron-taub/Ex3-OOP/blob/main/data/G_20000_160000_0.png?raw=true">

### **G_30000_240000_0**
| | networkX | java | Python |
| -- | -- | -- | -- |
|shortest_path|00:00:00|00:00:02.174|0:01:15.748167|
|connected_components|00:00:00|00:00:00.573|00:00:00.599100|
|connected_component| |00:00:00.583|00:00:00.524967|

<img width="600" src="https://github.com/liron-taub/Ex3-OOP/blob/main/data/G_30000_240000_0.png?raw=true">