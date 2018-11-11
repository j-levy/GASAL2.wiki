Here is the roadmap of this project. It consists in 6 independent points that can be addressed in any order. 

Finished points are in **bold**.

The point I am currently working on is in *italic*.

1. **For overlapping CPU and GPU execution in GASAL2, memory is allocated on the CPU using cudaMallocHost() API function and deallocated using cudaFreeHost() . These functions are time expensive. Therefore, the user has to guess the largest possible memory used and allocate it once at the start of the program. If the actual memory used goes above the allocation, GASAL2 forces the program to exit. This is annoying sometimes. GASAL2.5 shall seamlessly allocate more memory if more memory is used, hence, the user does not have to worry about the memory size to be allocated at the beginning of the program. The concept is similar to C++ vector. [Done]**
2. **GASAL2 computes the full dynamic programming (DP) matrix. In many situation banded alignments are much faster in which only a band of cells along the main diagonal of the DP matrix are computed. This extension will substantially improve the performance of GASAL2.[Done]**
3. **The library in its current form aligns the sequences as provided by the user. In many situations some of the sequences have to be reverse complemented. The impact of the added functionality should be minimal on library performance. [Done]**
4. ~~To achieve more performance, the library requires that the length of input sequences is always a multiple of 8. This requirement sometimes result in loss of performance at the user end. GASAL2.5 shall be able to run with any sequence length at nearly full speed.~~ [Dropped]
5. **There are several different kinds of semi-global alignments. Currently GASAL2 implements only one. GASAL2.5 shall have some other types of semi-global alignment which are common in DNA analysis. [Done]**
6. **Some minor extensions like reporting the second best alignment along with the best alignment and dealing with packed input sequences shall be implemented.[Done]**
7. (Additional personal goal) **Clean up the project, split files and name them in a meaningful way [Done]** (optional: add some interfaces to manipulate the data structure and write full-featured documentation)
8. (Additional personal goal) ~~Take a look at the CUDA API to determine kernel launch parameters (block size, etc.) at runtime.~~ [Doesn't produce good results because of kernel occupancy]