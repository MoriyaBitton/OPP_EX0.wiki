**private method:**

    private HashMap<Integer, ex0.node_data> V;
    private int numEdges;
    private int MC;

**function:**

* public Graph_DS() - empty contractor
* public Graph_DS (HashMap<Integer, node_data> V, int numEdges, int MC) - Contractor for Graph_Algo
* public node_data getNode(int key) 
* public boolean hasEdge(int node1, int node2) - O(1)
  return true if n1 and n2 are niberhood 
* public void addNode(node_data n) - O(1)
* public void connect(int node1, int node2) - O(1)
* public Collection<node_data> getV() - O(1)
* public Collection<node_data> getV(int node_id) - O(1)
* public node_data removeNode(int key) - O(n)
* public void removeEdge(int node1, int node2) - O(1)
* public int nodeSize() - O(1)
* public int edgeSize() - O(1)
* public int getMC() 