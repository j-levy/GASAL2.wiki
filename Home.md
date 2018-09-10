Welcome to the GASAL2 wiki!

I am Jonathan LEVY, a Master student at Delft University of Technology. I am currently working on GASAL2 as an Extra Project with the Computer Engineering Department, to help expand the library and improve it on various points. 

## Roadmap

My roadmap consists of 6 directions of improvement, that can be done in any order. The features that are done are in bold.

1. **For overlapping CPU and GPU execution in GASAL2, memory is allocated on the CPU using cudaMallocHost() API function and deallocated using cudaFreeHost() . These functions are time expensive. Therefore, the user has to guess the largest possible memory used and allocate it once at the start of the program. If the actual memory used goes above the allocation, GASAL2 forces the program to exit. This is annoying sometimes. GASAL2.5 shall seamlessly allocate more memory if more memory is used, hence, the user does not have to worry about the memory size to be allocated at the beginning of the program. The concept is similar to C++ vector. [Done]**
2. GASAL2 computes the full dynamic programming (DP) matrix. In many situation banded alignments are much faster in which only a band of cells along the main diagonal of the DP matrix are computed. This extension will substantially improve the performance of GASAL2.
3. The library in its current form aligns the sequences as provided by the user. In many situations some of the sequences have to be reverse complemented. The impact of the added functionality should be minimal on library performance.
4. To achieve more performance, the library requires that the length of input sequences is always a multiple of 8. This requirement sometimes result in loss of performance at the user end. GASAL2.5 shall be able to run with any sequence length at nearly full speed.
5. There are several different kinds of semi-global alignments. Currently GASAL2 implements only one. GASAL2.5 shall have some other types of semi-global alignment which are common in DNA analysis. 
6. Some minor extensions like reporting the second best alignment along with the best alignment and dealing with packed input sequences shall be implemented.

## Progress

You can find my past and current progress in the [[Weekly Logs|Logs]] page.

## I am interested in running GASAL2. Is there any information here ?

If you are looking after how to use GASAL2, I would advise you to go to the [author's own repository](https://github.com/nahmedraja/GASAL2), and check the original README file.


