Welcome to the Computational-Astrophysics wiki!
Here's what we're each working on:


|      Task / Method   | Status: Carly | Status: Chris | Status: Rose | Status: Phoebe |
| -------------------- | ------------- | ------------- | ------------ | -------------- |
|Example Method        |               |               |     N/A      |      Done      |
|Profiling - Time      |               |               | Done 23.1.25 |      Done      |
|Profiling - Memory    |               |               | x            |       x        |
|Module 1 - pylint     |               |               |              |       x        |
|Module 2 - Optimising (CPU) |test with N=1000,10000,100000  |               |              |                |
|Module 2 - Optimising (Memory) |      |               |              |test with N=1000,10000,100000|
|Module 3 - Compiling  |               |               |         x    |                |
|Module 3 - GPU        |               |test with N=1000,10000,100000|              |                |
|Module 3 - Cython     |               |               |test with N=1000,10000,100000 & without plt|                |
|Module 4 - Threading  |               |               |              |                |
|Module 4 - Multiprocessing|           |               |              |                |
|Module 4 - Dask       |test with N=1000,10000,100000|               |              |                |
|Hypotheses            |     Done      |               | x            |      Done      |
|Profiling - CPU       |     Done      |               | x            |      Done      |
|Report - Writing      |               |               |              |                |
|Slides - Building     |       x       |               |              |                |

CPU: how are the cores used before and after optimisations approach (are there trends across our architectures?) <- only if we have time 

# Results
Most time consuming methods in sph.py: 
1. getAcc: Cumulative Time: 1.329 seconds in the profiling file
2. getDensity: Cumulative Time: 1.221 seconds in the profiling file
3. W: Cumulative Time: 0.725 seconds in the profiling file
4. gradW: Cumulative Time: 0.411 seconds in the profiling file
5. getPairwiseSeparations: 0.520 seconds in the profiling file

Most memory allocated:
1. gradW - has multiple large memory allocations that can be optimized. Specifically with the calculations and creation of large arrays.
2. getPairwiseSeparations - allocates a lot of memory due to transposing arrays which can be optimized. 

# Optimisations Done: 
Carly: 
W: Only consider distances within h 
getDensity(): use the optimised W method leads to the biggest speedup 
getPairwiseSeperations(): using in-place method with float32 casting of input data gives biggest speed up. 
TODO: test the different getPairwiseSeperation() implementation on different architectures to see if this makes a difference. 

# Optimisations TODO: 
gradW: optimize memory allocations in this function

getPairwiseSeperations(): optimize while we use memoryview() in main method 

main method allocation, structure

# GPU
- changed numpy to cupy
- resulting time difference: 51s instead of 53s => not much
- todo: remove visualization overhead, increase problem size: maybe then GPU acceleration has more of an impact