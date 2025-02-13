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
|Module 4 - Threading  |               |               |         x    |                |
|Module 4 - Multiprocessing|           |      x        |              |                |
|Module 4 - Dask vs. Module 2|            |               |              |                |
|Hypotheses            |     On Going  |               | Not Started  |      Done      |
|Profiling - CPU       |     Done      |               | Not Started  |      Done      |

CPU: how are the cores used before and after optimisations approach (are there trends across our architectures?) <- only if we have time 

Grade Requirements:
|Done?|Grade|Requirement|
|-----|-----|-----------|
||D|Profiling Code|
||D|Identifying bottlenecks|
||D|Analyzing serial performance|
||D|Report: Problem to Solve|
||D|Report: Methods for Profiling|
||C|Optimizing with Cython/compiled code|
||C|Profile Cython/compile-optimized code|
||C|Report: Implementation for Profiling|
||C|Report: Implementation for Optimization|
||B|Optimize with GPU|
||B|Profile GPU-optimized code|
||B|Report: Result|
||A|Optimize with parallelism (multiprocessing or Dask)|
||A|Profile serial & parallelized|
||A|Report: Critical Discussion|
||A|Presentation|

# Results
Most time consuming methods in sph.py: 
1. getAcc: Cumulative Time: 1.329 seconds in the profiling file
2. getDensity: Cumulative Time: 1.221 seconds in the profiling file
3. W: Cumulative Time: 0.725 seconds in the profiling file
4. gradW: Cumulative Time: 0.411 seconds in the profiling file
5. getPairwiseSeparations: 0.520 seconds in the profiling file

# Optimisations Done: 
Carly: 
W: Only consider distances within h 
getDensity(): use the optimised W method leads to the biggest speedup 
getPairwiseSeperations(): using in-place method with float32 casting of input data gives biggest speed up. 
TODO: test the different getPairwiseSeperation() implementation on different architectures to see if this makes a difference. 

# Optimisations TODO: 
gradW: 

# GPU
- changed numpy to cupy
- resulting time difference: 51s instead of 53s => not much
- todo: remove visualization overhead, increase problem size: maybe then GPU acceleration has more of an impact