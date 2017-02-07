### S
Currently, the graph is represented as an adjacency list. This adjacency list is implemented as a contiguous array of pointers to `Node` objects. 

Each Node object has a `data` field, and a `next` field. The `Graph` object sets these fields when adding nodes/edges. 

We can print out the adjacency list using `Graph::print()`.

### A
The contiguous array of pointers was motivated when we thought the type of the data/id was going to be integer. Allowing more generic `item_type`\`s has lead to adding unseen nodes in chronological order to the contiguous array, thereby destroying any hopes of associating the index in the contiguous array with the data/id. The advantage is being able to create graphs with any type of `item_type`. The disadvantage is having to search through the entire array to find a certain node. 

### R
