# algorithm-
bfs
Problem 3
In a DAG, the number of s→t paths is finite and can be counted by dynamic
programming.
For any vertex v, every s → t path goes through v if the number of s → t paths
that pass through v equals the total number of s → t paths.
In a DAG, the number of s → t paths that pass through v is simply:
(paths s → v) * (paths v → t).
So a vertex v≠s,t is an (s,t)-cut vertex if
forward[v]⋅backward[v] = forward[t],with the side conditions forward [v]>0 and
backward[v]>0
Algorithm
Directed acyclic graph G=(V,E)G=(V,E)G=(V,E) with unique source sss and
unique sink t.
Forward DP (path from s)
Init an array forward with zero, set forward [s] = 1.
For every edge u → v,
Forward [v] += forward[u]
Forward [v] is the number of [path from s to v.
Total = forward[t] be the toal number of paths form s to v.
Backward DP (path s to t)
INit backward with zero, set backward[t] = 1. Scanning vertices in reverse
topological order. For every ed u u → v
Backward[u] += backward[v]
Returning all vertices
Forward[v] > 0 and backward[v] > 0
And forward[v] * backward[v] == total
Shortly,
Forward[v] counts exactly the number of s → vpaths; backward[v] counts v → t
paths.
In a DAG, each s → t path that goes through v is formed by choosing one s → v
path and one v → t path no overlaps or cycles so the count is their product.
Therefore v lies on all s → t paths iff that product equals the total s → t path
count
