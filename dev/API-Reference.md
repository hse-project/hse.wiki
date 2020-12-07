See the HSE API documentation in the
[`hse.h`](https://github.com/hse-project/hse/blob/master/include/hse/hse.h)
header file.

There are also examples of using the HSE API in the
[`samples`](https://github.com/hse-project/hse/blob/master/samples)
directory.

# Using a Custom Allocator

We understand that some of our users may want to substitute custom allocators
where we have used C standard library allocation functions. Below are some of
the functions your custom allocator might override. Be aware that overriding
these or other functions may impact performance, introduce bugs, or have other
unintended consequences.

* `malloc`
* `calloc`
* `realloc`
* `free`
* `posix_memalign`
* `aligned_alloc`
* `strdup`, although `strdup` is limited to the hse_params code

It is important to note however that HSE has some custom use-case specific
allocators within it based on `mmap` for various performance reasons. These
cannot realistically be substituted.
