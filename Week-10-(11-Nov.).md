At the beginning of the week, I finally cracked the bug I was spending so much time on, allowing me to instantiate my new data structures correctly and provide clear, reusable, extendable code.

Basically, the goal was to store the kernel results in a separate data structure (under a new `struct`). But several problems arose when trying to allocate GPU memory from host side using cudaMalloc and cudaHostAlloc functions. Finally, I found a way to create all necessary structures in a correct fashion:

- A first instance is storing all the results on host side (so the data structure pointer and its fields are on host)
- A second instance is declared on host but its fields are malloc'd on device, to create the space there,
- A third instance is declared directly on device, and its fields are set to point to the memory maps malloc'd by the previous instance.

I could achieve the second best results without much trouble after this.

In the middle of the week, Nauman, Zaid and I met to make a quick report of the progress and to suggest some future points, as they accepted me to do my Master thesis with them on the same topic.

Last but not least, I read the current article from Nauman and the reviewers' comments, and I started to draw some kind of new layout for the next revision. I started designing bullet points and headlines of what should be added, where, and special comments for some parts. This outline is posted in the Overleaf online storage, and I will suggest it to Nauman when I think I'm fully done on it. (probably in the next days, tomorrow or the day after.)