# Assignment_bfs_dfs
# ---------------------------------------------------------
# (i) Algorithms
# ---------------------------------------------------------
#
# BFS (Breadth First Search) - uses a queue
#   1. Put the start node in the queue and mark it as visited
#   2. Take the first node out of the queue and print it
#   3. Look at all its neighbours. If a neighbour has not been visited,
#      mark it as visited and add it to the back of the queue
#   4. Repeat steps 2 and 3 until the queue is empty
#
# DFS (Depth First Search) - uses a stack
#   1. Push the start node onto the stack
#   2. Pop the top node from the stack
#   3. If it has not been visited, mark it as visited and print it
#   4. Push all its unvisited neighbours onto the stack
#   5. Repeat steps 2 to 4 until the stack is empty
#
# Both take O(V + E) time, where V = number of nodes and E = number of edges.
# BFS goes level by level, DFS goes as deep as it can before backtracking.


# ---------------------------------------------------------
# (ii) Program
# ---------------------------------------------------------
from collections import deque

# the graph is stored as a dictionary (adjacency list)
graph = {
    'A': ['B', 'C'],
    'B': ['A', 'D', 'E'],
    'C': ['A', 'F'],
    'D': ['B'],
    'E': ['B'],
    'F': ['C']
}


def bfs(graph, start):
    visited = [start]
    queue = deque([start])

    while queue:
        node = queue.popleft()
        print(node, end=" ")

        for neighbour in graph[node]:
            if neighbour not in visited:
                visited.append(neighbour)
                queue.append(neighbour)


def dfs(graph, start):
    visited = []
    stack = [start]
    
