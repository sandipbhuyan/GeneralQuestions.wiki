# Traveling Salesman Problem
This is a simple and clear problem. We will have a brief discussion about this problem. Let us check a condition that, we have a number of cities and the path between each cites along with the shortest distance. The problem is to find the shortest path to travel all the cities exactly once and return back to the city where you have started your visit. This problem is known as **Traveling Salesman Problem**.
## Approaches
The one method to solve the problem is through [Himiltonian Cycle](https://www.geeksforgeeks.org/hamiltonian-cycle-backtracking-6/). The difference between hamiltonian cycle and TSP is that in `Hamiltonian Cycle` we need to find wheater there is a tour that visits every node exactly once, but in TSP we know that the `hamiltonian cycle` exists, in fact, there are so many hamiltonian cycles in the graph but the matter is we need to find the minimum `Hamiltonian cycle`.

### Solution and method to solve
There are so many different approaches to solve the problem. That is why we don't have a particular time complexity for this problem.
- Consider city 1 (let say 0th node) as the starting and ending point. Since the route is cyclic, we can consider any point as the starting point.
- Start traversing from the source to its adjacent nodes in dfs manner.
- Calculate the cost of every traversal and keep track of the minimum cost and keep on updating the value of the minimum cost stored value.
- Return the permutation with minimum cost.
### Code
```
class GFG 
{ 
	static int tsp(int[][] graph, boolean[] v, 
				int currPos, int n, 
				int count, int cost, int ans) 
	{ 

		if (count == n && graph[currPos][0] > 0) 
		{ 
			ans = Math.min(ans, cost + graph[currPos][0]); 
			return ans; 
		} 

		for (int i = 0; i < n; i++) 
		{ 
			if (v[i] == false && graph[currPos][i] > 0) 
			{ 

				// Mark as visited 
				v[i] = true; 
				ans = tsp(graph, v, i, n, count + 1, 
						cost + graph[currPos][i], ans); 

				// Mark ith node as unvisited 
				v[i] = false; 
			} 
		} 
		return ans; 
	} 

	public static void main(String[] args) 
	{ 

		int n = 4; 

		int[][] graph = {{0, 10, 15, 20}, 
						{10, 0, 35, 25}, 
						{15, 35, 0, 30}, 
						{20, 25, 30, 0}}; 
 
		boolean[] v = new boolean[n]; 

		v[0] = true; 
		int ans = Integer.MAX_VALUE; 

		ans = tsp(graph, v, 0, n, 1, 0, ans); 

		System.out.println(ans); 
	} 
} 

// This code is contributed by Rajput-Ji 
```
# References
- [Geeks for Geeks](https://www.geeksforgeeks.org/travelling-salesman-problem-implementation-using-backtracking/)
- [Hamiltonian Cycle](https://www.geeksforgeeks.org/hamiltonian-cycle-backtracking-6/)