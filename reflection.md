Section 1

Cache Behavior Lab
==================
Comparing row-major vs column-major matrix traversal

--- Matrix Size: 1000 x 1000 ---
Row-major:    3.48 ms (sum: 49500000)
Column-major: 4.84 ms (sum: 49500000)
Ratio (col/row): 1.39x

--- Matrix Size: 2000 x 2000 ---
Row-major:    8.02 ms (sum: 198000000)
Column-major: 19.79 ms (sum: 198000000)
Ratio (col/row): 2.47x

--- Matrix Size: 4000 x 4000 ---
Row-major:    20.83 ms (sum: 792000000)
Column-major: 106.25 ms (sum: 792000000)
Ratio (col/row): 5.10x

--- Matrix Size: 8000 x 8000 ---
Row-major:    74.25 ms (sum: 3168000000)
Column-major: 434.14 ms (sum: 3168000000)
Ratio (col/row): 5.85x
==================


Section 2

gcc -O0 cache_lab.c -o cache_O0 && ./cache_O0
Cache Behavior Lab
==================
Comparing row-major vs column-major matrix traversal

--- Matrix Size: 1000 x 1000 ---
Row-major:    3.84 ms (sum: 49500000)
Column-major: 3.02 ms (sum: 49500000)
Ratio (col/row): 0.79x

--- Matrix Size: 2000 x 2000 ---
Row-major:    4.43 ms (sum: 198000000)
Column-major: 16.74 ms (sum: 198000000)
Ratio (col/row): 3.78x

--- Matrix Size: 4000 x 4000 ---
Row-major:    21.01 ms (sum: 792000000)
Column-major: 118.87 ms (sum: 792000000)
Ratio (col/row): 5.66x

--- Matrix Size: 8000 x 8000 ---
Row-major:    83.19 ms (sum: 3168000000)
Column-major: 394.26 ms (sum: 3168000000)
Ratio (col/row): 4.74x
==================

gcc -O2 cache_lab.c -o cache_O2 && ./cache_O2
Cache Behavior Lab
==================
Comparing row-major vs column-major matrix traversal

--- Matrix Size: 1000 x 1000 ---
Row-major:    0.21 ms (sum: 49500000)
Column-major: 4.01 ms (sum: 49500000)
Ratio (col/row): 19.36x

--- Matrix Size: 2000 x 2000 ---
Row-major:    1.34 ms (sum: 198000000)
Column-major: 16.99 ms (sum: 198000000)
Ratio (col/row): 12.67x

--- Matrix Size: 4000 x 4000 ---
Row-major:    7.06 ms (sum: 792000000)
Column-major: 73.15 ms (sum: 792000000)
Ratio (col/row): 10.36x

--- Matrix Size: 8000 x 8000 ---
Row-major:    28.72 ms (sum: 3168000000)
Column-major: 283.31 ms (sum: 3168000000)
Ratio (col/row): 9.86x
==================

gcc -O3 cache_lab.c -o cache_O3 && ./cache_O3
Cache Behavior Lab
==================
Comparing row-major vs column-major matrix traversal

--- Matrix Size: 1000 x 1000 ---
Row-major:    0.16 ms (sum: 49500000)
Column-major: 2.11 ms (sum: 49500000)
Ratio (col/row): 13.45x

--- Matrix Size: 2000 x 2000 ---
Row-major:    1.31 ms (sum: 198000000)
Column-major: 13.95 ms (sum: 198000000)
Ratio (col/row): 10.65x

--- Matrix Size: 4000 x 4000 ---
Row-major:    6.09 ms (sum: 792000000)
Column-major: 60.37 ms (sum: 792000000)
Ratio (col/row): 9.91x

--- Matrix Size: 8000 x 8000 ---
Row-major:    22.77 ms (sum: 3168000000)
Column-major: 254.05 ms (sum: 3168000000)
Ratio (col/row): 11.16x
==================

Even at -O3, the performance gap remains. The compiler can optimize instruction-level efficiency, but it cannot change how memory is accessed without altering the program.


Section 3

long long traverse_row_major()


long long traverse_column_major()

The assembly for both functions is very similar, with nearly identical loops and instructions. The main difference is in how memory is accessed. Row-major traversal accesses contiguous memory, while column-major traversal jumps between rows. This shows the performance difference comes from cache behavior, not the instructions themselves.


Section 4

C stores 2D arrays in row-major order, meaning that elements in the same row are placed next to each other in memory. For example, matrix[0][0], matrix[0][1], and matrix[0][2] are stored contiguously, followed by the next row. This layout has a direct impact on performance because modern CPUs rely heavily on cache to speed up memory access.

During row-major traversal, the program accesses elements in the exact order they are stored in memory. When the CPU fetches data, it loads a full cache line, typically 64 bytes, which contains multiple adjacent elements. Since the next elements needed are already in that cache line, most accesses result in cache hits. This efficient use of spatial locality allows the CPU to process data quickly with minimal memory latency.

In contrast, column-major traversal accesses elements that are far apart in memory. Instead of moving sequentially, it jumps from one row to another when accessing the same column index. As a result, each access often requires loading a new cache line, even though most of the data in that line is not used. This leads to a high number of cache misses and significantly slower performance. The compiler cannot fix this issue because it does not change the logical access pattern of the program. Reordering the loops would alter how memory is accessed, which is beyond what standard optimizations are allowed to do without changing program behavior.


Understanding cache behavior is important for my final project because performance depends not just on algorithms, but also on how data is accessed. I will use data structures like arrays or vectors that store data contiguously in memory. I will also design loops to access elements sequentially whenever possible. This will help reduce cache misses and improve overall efficiency.