# Directed weighted graph 

## here we going to explain about the class and interface "directed_weighted_graph"
####  This interface represents a directional weighted graph.
####  The interface has a road-system or communication network in mind  
####  and support a large number of nodes (over 100,000).
####  The implementation based on an efficient compact representation 

## the function that the class got are:

	
#### public node_data getNode(int key)
```
  returns the node_data by the node_id,
  the function get the parameter "key" is the node_id,
  and the function return null if there is no node_data with the given key.
  in order to make the function more efficient we created HashMap(_graphNodes) that contains <Integer, node_data> 
  integer that represent the unique id associated with the right node_data
```
	 

#### public edge_data getEdge(int src, int dest);
```
     returns the data of the edge (src,dest), null if none
     the parameter src - is the source of the edge  
     the parameter dest - is the destination of the edge
```
#### public void addNode(node_data n);
```
	 adds a new node to the graph with the given node_data.
	 insert the node to the _graphNodes HashMap<Integer, node_data>  the integer represent the unique id associated with node_data
```
#### public void connect(int src, int dest, double w)
```
    Connects an edge with weight w between node src to node dest.
    the parameter src - is the source of the edge.
    the parameter dest - is the destination of the edge.
    the parameter w - positive weight representing the cost (aka time, price, etc) between src-->dest.
    in order to make the function more efficient we created HashMap(_graphNodes) that contains <Integer, node_data> 

```
#### public Collection<node_data> getV();
```
	  This method returns a pointer (shallow copy) for the
	  collection representing all the nodes in the graph. 
```
	
#### public Collection<edge_data> getE(int node_id);
```
	 This method returns a pointer (shallow copy) for the
	 collection representing all the edges getting out of 
	 the given node (all the edges starting (source) at the given node). 
         in the class NodeData we save HashMap that hold all the edge_data that the given node is the source   
```

#### public node_data removeNode(int key);
```
	  Deletes the node (with the given ID) from the graph -
	  and removes all edges which starts or ends at this node.
	  return the data of the removed node (null if none). 
          the parameter "key" is the node_id
```
#### public edge_data removeEdge(int src, int dest);
```
	 Deletes the edge from the graph,
	 the parameter src is the source of the edge
	 the parameter dest is the destantion of the edge 
	 return the data of the removed edge (null if none).
```
#### public int nodeSize();
```
	Returns the number of vertices (nodes) in the graph.
	we store all the nodes of the graph in the HashMap _graphNodes so we return the size of the HashMap 
```	
#### public int edgeSize();
```	
	Returns the number of edges (assume directional graph).
        we use private counter to count the edges
```	
#### public int getMC();
```	
 Returns the Mode Count - for testing changes in the graph.
 we use private counter to count the changes in the graph.
```	

