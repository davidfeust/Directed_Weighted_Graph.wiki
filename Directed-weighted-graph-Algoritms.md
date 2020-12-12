##  This interface represents a Directed (positive) Weighted Graph Theory Algorithms
###  including the following function:

#### public void init(directed_weighted_graph g);
```
  Initilaize the graph on which this set of algorithms operates on.
  the parameter g is directed_weighted_graph 
```


#### public directed_weighted_graph getGraph();
```
      Return the underlying graph of which this class works.
      return directed_weighted_graph
 ```
#### public directed_weighted_graph copy();
 ```
     Compute a deep copy of this weighted graph.
     return deep copy of this weighted graph.
     we implement this function by sending the graph to the copy constructor in the WDGraph_DS class  
 ```
#### public boolean isConnected();
 ```
     Returns true if and only if (iff) there is a valid path from each node to each
     other node (strongly connected)
     we created function connectedCheck that help us to tag every node
     that connected to the starting node, from there we check the neighbors and so on
     if the sum of the connected node doesn't equal to the size of the graph we return false
     otherwise we return true  
 ```
#### public double shortestPathDist(int src, int dest);
 ```
      returns the length of the shortest path between source to the destination 
      Note: if no such path --> returns -1
      the parameter src - start node
      the parameter dest - end (target) node
      in the function we initializing the weight of the nodes 
      then set the right weight using Dijkstra's algorithm*
      then we return the destination node's weight 

      *Dijkstra's algorithm to know more about the algorithm you can visit here:
      - https://www.geeksforgeeks.org/dijkstras-shortest-path-algorithm-greedy-algo-7/
      - https://github.com/hodefiDavid/ex1 in the read me file
 ```
#### public List<node_data> shortestPath(int src, int dest);
 ```
      returns the the shortest path between source to the destination  - as an ordered List of nodes:
      src--> n1-->n2-->...dest
      Note: if no such path --> returns null;
      the parameter src - start node
      the parameter dest - end (target) node
      in the function we initializing the weight of the nodes 
      then set the right weight using Dijkstra's algorithm*
      then we collect all the nodes from the destination to the source 
      by checking if the weight of the next node equal to the edge weight 
      plus the weight of the next node until we reach the source node
     
      *Dijkstra's algorithm to know more about the algorithm you can visit here:
      - https://www.geeksforgeeks.org/dijkstras-shortest-path-algorithm-greedy-algo-7/
      - https://github.com/hodefiDavid/ex1 in the read me file
 ```

#### public boolean save(String file);

 ```
     Saves this weighted (directed) graph to the given
     file name - in JSON format
     the parameter file - the file name (may include a relative path).
     the function return true - iff the file was successfully saved
 ```

#### public boolean load(String file);
 ```
     This method load a graph to this graph algorithm.
     if the file was successfully loaded - the underlying graph
     of this class will be changed (to the loaded one), in case the
     graph was not loaded the original graph remain "as is".
     the parameter file - file name of JSON file
     the function return true - iff the graph was successfully loaded.
 ```
