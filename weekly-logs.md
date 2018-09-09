# Weekly logs

Here you will find all the pages for th weekly logs I write.

[Week 1 - 09/09](#w1)


<a href="w1"></a>
## Week 1 (09/09)

On this first week, I made myself familiar with the project, and I configured it to be able to run it locally. I could have stayed with running it entirely from the Computer Engineering server, but being able to run it locally has several advantages:

- I can work offline, which is quite interesting all the more considering that my laptop has weird authentication problems on the *eduroam* network (I get kicked out randomly),
- I can run GASAL2 directly whenever I need to, it's simpler and faster,
- and maybe most importantly, if I manage to make the computer crash, I am crashing my personal laptop which I can restart easily, and not a huge server that a lot of people are currently relying on.

After configuration, I started to work on the first issue that was pointed: the memory allocation on the host side is not expandable, and this can be a problem since the size of the target batch is not always known by advance. While I was working on understanding the code and refactoring the data structure, I fixed some problems related to that issue. To put is shortly:

| Original situation | Solution | Improvement |
|:------------------|:--------|:-----------|
|the batch sizes were entered at compilation time for the test program. | This has been removed, and batch sizes are deduced when reading the file. | The library and the program can be recompiled independently.|
|The test program allocated twice as much memory as it needed, and didn't check anything when adding the padding.|The allocated size is exactly the needed size + maximum padding size (+7 bytes for %8 padding)|Padding has been moved to the library side, and less resources are consumed.|
|The host memory in the GASAL2 data structure was filled by *memcpy* in the test program|A dedicated function has been created, and provides an interface to fill the data on host side|The test program is simpler and the library is more usable.|
|The host memory size for batches has to be "guessed" and a single allocation determines its size. | A new data structure of linked list is created, `host_batch_t`, which contains a block of data, the offset of this data, and a pointer to the next page.| There is still a bug when copying the pages from host to device, but the goal is to implement that extensible memory storage.|

At the moment, the behaviour of the host memory is the following: whenever the function that fills the host memory is trying to access a memory index further than what's currently available, instead of raising SEGFAULT or making the program exit, it creates another memory block of the same size as the current total size, then make the pointer of last block of the linked list point to the newly created block. Dedicated functions to create a new element, to print the current list, to fill the structure, and to destroy the whole list are implemented. 






