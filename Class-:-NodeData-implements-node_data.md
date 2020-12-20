**private method:**

        private int Key, Tag;
        private HashMap<Integer,node_data> ni =new HashMap<>();
        private String Info;
        private static int nodeId = 0;

**function: **

* public NodeData(int Key, int Tag, Collection<node_data> ni, String Info)
* public NodeData(node_data nd) 
* public NodeData() 
* public int getKey()
* public Collection<node_data> getNi() 
* public boolean hasNi(int key) 
* public void addNi(node_data t) 
* public void removeNode(node_data node) 
* public String getInfo() 
* public void setInfo(String s) 
* public int getTag()
* public void setTag(int t)