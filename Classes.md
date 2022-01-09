The implementation of the the below algorithms based on the OOP-Ex3 project, but there are some modifications.

# API

## Node Class:

• Key -  A key that is used to as each node’s ID.\
• Location -  An object that represent the location of the node.\
• Wieght – A variable that get the weight of the node, there is an option to update the weight of the vertex,helps in calculating functions in DiGraph and GraphAlgo.\
• Info –  A variable that get the information of the node by String, there is an option to update the Info of the vertex, helps in calculating functions in DiGraph and GraphAlgo.\
• Tag- A variable that used by default.\
• E_out - A variable that get the amount of the nodes that connected to (into) other node.\
• E_in - A variable that get the amount of the nodes that connected from other node.


## DiGraph Class:

| __Main Method__ | __Description__ | __Output__ |
| :---------------- | :---------------- | :---------------|
| v_size() | Number of vertices in this graph | Integer |
| e_size() | Number of edges in this graph | Integer |
| get_all_v() | A dictionary of all the nodes in the Graph | Dictionary |
| all_in_edges_of_node(int) | A dictionary of all the nodes connected to (into) node_id | Dictionary |
| all_out_edges_of_node(int) | A dictionary of all the nodes connected from node_id | Dictionary |
| get_mc() | Current version of this graph | Dictionary |
| add_edge(int, int, float) | Adds an edge to the graph | Bool |
| add_node(int, pos: tuple) | Adds a node to the graph | Bool |
| remove_node(int) | Removes a node from the graph | Bool |
| remove_edge(int, int) | Removes an edge from the graph | Bool |

__`More private functions:`__
**_getNode(int):_** Method that get the node ID in the dictionary of nodes.


## GrapgAlgo Class:

| __Main Method__ | __Description__ | __Output__|
| :---------------- | :---------------- | :-------------|
| get_praph() | The directed graph on which the algorithm works on | GraphInterface |
| load_from_json(str) | Loads a graph from a json file | Bool |
| save_to_json(str) | Saves the graph in JSON format to a file | Bool | 
| shortest_path(int, int) | The shortest path from node id1 to node id2 using Dijkstra's Algorithm | Float, List |
| TSP(List[int]) | Finds the shortest path that visits all the nodes in the list | List[int], Float |
| centerPoint() | Finds the node that has the shortest distance to it's farthest node | Integer, Float |

  
__`More private functions:`__
  
**_algorithm_of_Dijkstra:_** The function is a helper function for the implementation of the TSP algorithm.\
The function receive a Node, represent the source node. Based on the Dijkstra's algorithm.\
Solves the problem of finding the easiest path from point in graph to destination in weighted graph. It is possible to find using       this algorithm, at this time, the fast paths to all the points in the graph. The algorithm calculates the weights of the nodes with     the desired edges each time and compares them. According to the algorithm we get the path with the lowest weight.\
_Complexity: (O(V+E)), |V|=number of nodes, |E|=number of edges._

**_nodes_data_pos(int):_** Return the geolocation of a specific node. A helper function to the Game class.

**_findTheLongestPath:_** Return the longest path between the shortest paths.

**_class Priority:_** This class is implemented to help to the priority queue in the Dijksrta algorithm. 


# Game:

## Client Class:
This class is given to us in advance. Representing the server api.

## Student_Code Class:
This class represents the implementation of the algorithm for running the game.\
Our goal was to execute the most efficient algorithm for collecting Pokemons in the shortest time and in the least amount of moves.\
The implementation was done by running the 'shortestPath' algorithm, based on the Dijkstra algorithm, between each agent and Pokemon.

__The auxiliary functions are divided into two areas:__

*To implement the efficient algorithm:*\
   * get_which_edge()
  

*To implement the pyGame:*\
  * scale()\
  * my_scale()\
  * draw_button()\
  * init_button()\
  * stop()

  







