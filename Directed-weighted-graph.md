# Directed weighted graph 

## here we going to explain about the class and interface "directed_weighted_graph"
####  This interface represents a directional weighted graph.
####  The interface has a road-system or communication network in mind  
####  and support a large number of nodes (over 100,000).
####  The implementation based on an efficient compact representation 

## the function that the class got are:

	
   * public node_data getNode(int key)
```
  returns the node_data by the node_id,
  the function get the parameter "key" is the node_id,
  and the function return null if there is no node_data with the given key.
  in order to make the function more efficient we created HashMap(_graphNodes) that contains <Integer, node_data> 
  integer that represent the unique id associated with the right node_data
```
	 

   * public edge_data getEdge(int src, int dest);
```
     returns the data of the edge (src,dest), null if none
     the parameter src - is the source of the edge  
     the parameter dest - is the destination of the edge
```
	* public void addNode(node_data n);
```
	 adds a new node to the graph with the given node_data.
	 insert the node to the _graphNodes HashMap<Integer, node_data>  the integer represent the unique id associated with node_data
```

 * Connects an edge with weight w between node src to node dest.
 * * Note: this method should run in O(1) time.
 * @param src - the source of the edge.
 * @param dest - the destination of the edge.
 * @param w - positive weight representing the cost (aka time, price, etc) between src-->dest.
 */
	public void connect(int src, int dest, double w);
	/**
	 * This method returns a pointer (shallow copy) for the
	 * collection representing all the nodes in the graph. 
	 * Note: this method should run in O(1) time.
	 * @return Collection<node_data>
	 */
	public Collection<node_data> getV();
	/**
	 * This method returns a pointer (shallow copy) for the
	 * collection representing all the edges getting out of 
	 * the given node (all the edges starting (source) at the given node). 
	 * Note: this method should run in O(k) time, k being the collection size.
	 * @return Collection<edge_data>
	 */
	public Collection<edge_data> getE(int node_id);
	/**
	 * Deletes the node (with the given ID) from the graph -
	 * and removes all edges which starts or ends at this node.
	 * This method should run in O(k), V.degree=k, as all the edges should be removed.
	 * @return the data of the removed node (null if none). 
	 * @param key
	 */
	public node_data removeNode(int key);
	/**
	 * Deletes the edge from the graph,
	 * Note: this method should run in O(1) time.
	 * @param src
	 * @param dest
	 * @return the data of the removed edge (null if none).
	 */
	public edge_data removeEdge(int src, int dest);
	/** Returns the number of vertices (nodes) in the graph.
	 * Note: this method should run in O(1) time. 
	 * @return
	 */
	public int nodeSize();
	/** 
	 * Returns the number of edges (assume directional graph).
	 * Note: this method should run in O(1) time.
	 * @return
	 */
	public int edgeSize();
/**
 * Returns the Mode Count - for testing changes in the graph.
 * @return
 */
	public int getMC();