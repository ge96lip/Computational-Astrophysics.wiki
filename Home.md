Welcome to the Computational-Astrophysics wiki!
Here's what we're each working on:


|      Task / Method   | Status: Carly | Status: Chris | Status: Rose | Status: Phoebe |
| -------------------- | ------------- | ------------- | ------------ | -------------- |
|Example Method        |               |               |     N/A      |      Done      |
|Profiling - Time      |               |               | Done 23.1.25 |      Done      |
|Profiling - Memory    |               |               | Not Started  |       x        |
|Module 2 - Optimising |      x        |               |              |                |
|Module 3 - Compiling  |               |               |         x    |                |
|Module 3 - GPU        |               |      x        |              |                |
|Module 3 - Cython     |               |               |              |                |
|Hypotheses            |               |               | Not Started  |      Done      |
|Profiling - CPU       |               |               | Not Started  |      Done      |

CPU: how are the cores used before and after optimisations approach (are there trends across our architectures?) <- only if we have time 

# Results
Most time consuming methods in sph.py: 
1. getAcc: Cumulative Time: 1.329 seconds in the profiling file
2. getDensity: Cumulative Time: 1.221 seconds in the profiling file
3. W: Cumulative Time: 0.725 seconds in the profiling file
4. gradW: Cumulative Time: 0.411 seconds in the profiling file
5. getPairwiseSeparations: 0.520 seconds in the profiling file

# Optimisations 
Carly: 
W: Only consider distances within h 
getDensity(): optimised method using batch KD-tree queries and vectorization has the same time as getDensity() using the optimised W method. 
Which approach optimizedGetDensity_fast() or getDensity() with optimizedW():
Features | getDensity() (vectorized) | optimizedGetDensity_fast() (KD-tree)
-- | -- | --
Execution Time | 0.00s (instantaneous) | 0.00s (also fast, but includes looping)
Algorithm Type | Fully vectorized operations | KD-tree for neighbor lookup + loop
Pairwise Distance Calculation | Computed once for all pairs (N × N matrix) | Computed multiple times (looping over N particles)
Kernel Application | Kernel Application Fully vectorized(fast) | Applied in a loop (slower)
Memory Access | Efficient memory access (batch operations) | Less efficient (element-wise updates)
Computational Complexity | $O(N^2)$ but optimized via NumPy | $O(N \log N)$ due to KD-tree + loop overhead

 