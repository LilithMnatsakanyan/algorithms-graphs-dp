# Graph algorithms and dynamic programming in Python

Graph algorithms and dynamic-programming solutions in plain Python, including eight LeetCode problems with their own write-ups.

## Graph algorithms

| File | Algorithm |
|---|---|
| `bfs.py` | Breadth-first search |
| `dfs.py` | Depth-first search |
| `find_connected_components.py` | Connected components with an iterative DFS |
| `dungeon_shortest_path_bfs.py` | Shortest path through a grid "dungeon" with BFS, with path reconstruction |
| `topological_sort.py` | Topological sort |
| `kahn_topological_sort.py` | Topological sort with Kahn's algorithm (in-degrees) |
| `dijkstra.py` | Dijkstra's shortest path |
| `bellman_ford.py` | Bellman–Ford shortest path |
| `floyd_warshall.py` | Floyd–Warshall all-pairs shortest paths |
| `longest_path_dag.py` | Longest path in a weighted DAG |
| `graph_visualize.ipynb` | Drawing a weighted directed graph with NetworkX |

## LeetCode problems

Each folder has the solution, a short README and screenshots of the accepted result.

| Folder | Problem | Topic |
|---|---|---|
| [`find_if_path_exists_in_graph`](find_if_path_exists_in_graph) | [Find if Path Exists in Graph](https://leetcode.com/problems/find-if-path-exists-in-graph/) | Graphs |
| [`find_center_of_star_graph`](find_center_of_star_graph) | [Find Center of Star Graph](https://leetcode.com/problems/find-center-of-star-graph/) | Graphs |
| [`redundant_connection`](redundant_connection) | [Redundant Connection](https://leetcode.com/problems/redundant-connection/) | Graphs |
| [`best_time_to_buy_and_sell_stock`](best_time_to_buy_and_sell_stock) | [Best Time to Buy and Sell Stock](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/) | Dynamic programming |
| [`best_time_to_buy_and_sell_stock_II`](best_time_to_buy_and_sell_stock_II) | [Best Time to Buy and Sell Stock II](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-ii/) | Dynamic programming |
| [`best_time_to_buy_and_sell_stock_III`](best_time_to_buy_and_sell_stock_III) | [Best Time to Buy and Sell Stock III](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-iii/) | Dynamic programming |
| [`jump_game_II`](jump_game_II) | [Jump Game II](https://leetcode.com/problems/jump-game-ii/) | Dynamic programming |
| [`target_sum`](target_sum) | [Target Sum](https://leetcode.com/problems/target-sum/) | Dynamic programming |

## Run

The scripts are standalone, each with an example graph or input:

```bash
python dijkstra.py
```

`graph_visualize.ipynb` needs `networkx` and `matplotlib`.
