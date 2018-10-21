I had two main goals during this week:

- First, figure some way to shrink down and generalize some parts of the kernel code, to avoid redundancy whenever possible, while still keeping the code clean and readable. Of course, any kind of performance loss is forbidden.
- Second, implement new specifications to choose from when running semi-global alignment, in order to allow the heads or the tails of the sequences to be skipped. (and keeping point 1 in mind.)

I have to admit that I had to spend much more time on the first task, because the second task depended on the result of how the code is factorized and organized. Even if I strove to find the best compromise between readability, re-usability and complete absence of performance loss, there's still work to do... (in particular, the files and their splitting is hardly even defined, and keeping thousands of lines in single files is the best way to shoot yourself in the foot and reduce your productivity).

To put it simply, I split the kernel file into several header files. Currently, the kernels are in header files, and the host code is in a CUDA `.cu` files. In the future, I think that the device code should be in a C++ `.cpp` file, and the device code in CUDA `.cu` files, correctly split to show meaning and structure to the project.

To obtain re-usability, I spent a lot of time to discover C++ templates and a much needed feature called template meta-programming. This allowed me to merge both WITH_START and WITHOUT_START versions of the kernels in a function-template, and to instantiate both template-functions at compilation time, with generated types thanks to a dedicated template to generate arbitrary types out of Int numbers.

This way, I figured out how to be able to generate any amount of different kernels out of a template-kernel, all at compilation time, with small changes, which was a key point in making custom rules for semi-global alignment. Then, I designed a specification for heads and tails skipping (specification that can be deduced by the compiler, important feature to be able to generate template-functions), and I created all the "pipework" to specify these argument from the CLI down to the template call.

Inside the semi-global kernel, I wrote the behaviour for heads skipping for non-start computing, but the behaviour for tail-skipping is still to be done. Futhermore, I will need to figure out how to implement these behaviours with the starting point computation, since the sequences are reversed when computing this (so it might get tricky here).



