The algorithms calculate the [Directed Weighted Graph](https://github.com/Idanturjeman/PokemonGame/wiki/Directed-Weighted-Graph), and we can used it for our pokemon game.

## The function methods

* ### isConnected()
Check if can get from arbitrary node to each node, and then check if can
 get from each node to the same arbitrary node.

* ### DFS(Graph g, Node n)
Set tag to VISITED in every Node in g that has path from n to it. **See also [DFS](https://en.wikipedia.org/wiki/Depth-first_search) for more info.**

* ### shortestPathDist(int src, int dest)
Used dijkstra's algo for calculated the shortset path from the source node to the destination ones in the best efficient way. **see [Dijkstra's algorithms](https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm) for more info.**

* ### copy()
Return a copy of the graph.