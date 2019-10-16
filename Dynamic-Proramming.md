# Dynamic Programming and Subproblems
In dynamic programming we devide a problem into multiple subproblems and find the solution of it separately. We store the solution of a subproblem to stop the redundant calculation of the perticular result. Due to this the property of dynamic programming are
- Overlaping Subproblem
- Optimal Substructure
Let us take the first part for our current blogpost which is Overlaping subproblem

## Overlaping Subproblem
Before going to the whole context let us see some important points,i.e why we need dynamic programming? In which scenarios we can use dynamic programming? what are the basic applications of dynamic programming?

### Need of Dynamic Programming
Suppose there is a problem we want to solve. If the solution of the problem have some certain task that is going to be done again and again, in this case except calculating the value again and again we can store the value in certain place and get the data from that when needed. If you are doing so then congratulations you are using dynamic programming knowlinglu or unknowlingly. This explains the scenarious in which you can use dynamic programming.
**Application for Dynamic Programming**
1. 0/1 knapsack problem
2. Mathematical optimization problem
3. All pair Shortest path problem
4. Reliability design problem
5. Longest common subsequence (LCS)
6. Flight control and robotics control
7. Time sharing: It schedules the job to maximize CPU usage
8. Cutting of rod
9. Bio Informatics(Floyd Warshall, LCS, Genetic Algoritm)

As we have discussed in the above section the use and application of the dynamic programming. But dynamic programming cannot be used where there is subproblems but each problems are not dependent to each other, ex. Binary search, Merge sort etc. . For this we use devide and conqure. So it is good to know when to use dynamic programming and when to use devide and conqure. After all algorithm design is meant to make the algorithm run fast in a optimised way, not in a theoratical way. If we will go in a theoratical way then we may apply dynamic programming into something which doesn't require it and ended up by increasing the time complexity. To explain my context let us take the example of calculating the `fibonacci series`. 
A fibonacci series code can be written like below
```
 int fibonacci(int num)
{
	if(num <= 1)
		return n;
	return fibonacci(n-1) + fibonacci(n-2);
}
```
If we see the data recursion call daigram we will able to see the same functions are calling and getting executed again and again. Let us take the example of to find the fibonacci series of fibonacci(5). If we analyse the fib structure the we will see the fibonacci(3) is being called several times(2 times). If we store the valueof fibonacci(3), then the number of execution will be reduced and we can get the output sooner. 

```
fibonacci(5) -> fibonacci(4) + fibonacci(3)
left child => fibonacci(4) -> fibonacci(3) + fibonacci(2)
		fibonacci(3) => fibonacci(2) + fibonacci(1)
				fibonacci(2) -> fibonacci(1) + fibonacci(0)
		fibonacci(2) -> fibonacci(1) + fibonacci(0)
Right child => fibonacci(3) => fibonacci(2) + fibonacci(1)
				fibonacci(2) -> fibonacci(1) + fibonacci(0)
```

As we can see in the above the fibonacci(3) is called twice. If we store the value in the table and look up in it then it will save a lot of time. To convert the programming into dynamic programming we can follow the below processes.

1. Memoization (Top Down)
2. Tabulation (Bottom Up)

#### Memoization
It follows the same recursive version with a little modification. In each itteration it will look into the lookup table first then if it is not there it will evaluate the value for that and will store the computed value in the look up table.

**Code**
```
public class Fibonacci 
{ 
final int MAX = 100; 
final int NIL = -1; 

int lookup[] = new int[MAX]; 

void _initialize() 
{ 
	for (int i = 0; i < MAX; i++) 
		lookup[i] = NIL; 
} 

int fib(int n) 
{ 
	if (lookup[n] == NIL) 
	{ 
	if (n <= 1) 
		lookup[n] = n; 
	else
		lookup[n] = fib(n-1) + fib(n-2); 
	} 
	return lookup[n]; 
} 

public static void main(String[] args) 
{ 
	Fibonacci f = new Fibonacci(); 
	int n = 40; 
	f._initialize(); 
	System.out.println("Fibonacci number is" + " " + f.fib(n)); 
} 

} 

```

#### Tabulation
In this process the data is being stored into a table at the first in a bottom up manner. **i.e** the values will be calculated first and when the data is required it will be injected. 
**code**
```

```
### Difference between tabulation and memoization
Both Tabulated and Memoized store the solutions of subproblems. In Memoized version, table is filled on demand while in Tabulated version, starting from the first entry, all entries are filled one by one. Unlike the Tabulated version, all entries of the lookup table are not necessarily filled in Memoized version.

# Conclusion
I think now we all have a overview how we can solve a problem through **subproblem overlapping**. If you have any quries then please send a mail to [sandipbhuyan@gmail.com](mailto:sandipbhuyan@gmail.com).

**Cheers**
Sandip

# References
1. [Geeks for Geeks](https://www.geeksforgeeks.org/overlapping-subproblems-property-in-dynamic-programming-dp-1/)
2. [The application of dynamic programming inproduction planning](https://aip.scitation.org/doi/pdf/10.1063/1.4982520)
3. [Include help](https://www.includehelp.com/algorithms/dynamic-programming-components-applications-and-elements.aspx)