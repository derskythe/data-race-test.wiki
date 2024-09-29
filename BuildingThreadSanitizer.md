## Valgrind-based version

**ThreadSanitizer** is not a part of the official Valgrind distribution, so you will have to download Valgrind and **ThreadSanitizer** separately.<br />
You will also have to apply a small patch to Valgrind.<br />

To build both 32-bit and 64-bit versions of **ThreadSanitizer** on Ubuntu Lucid 64-bit, you will need to first install several additional packages:

```bash
apt-get install subversion automake libc6-dbg libc6-dev-i386 g++-multilib
```

Then, just run the `./get_and_build_tsan.sh` script in your terminal window.

```bash
wget http://data-race-test.googlecode.com/svn/trunk/tsan/get_and_build_tsan.sh && \ 
chmod +x ./get_and_build_tsan.sh && \ 
./get_and_build_tsan.sh `pwd`/tsan_inst_tmp
```

> [!CAUTION]
>
> I didn't find a correct URL<br />
> 
> Please see a latest tutorial how to [build from sources](https://github.com/google/sanitizers/wiki/ThreadSanitizerDevelopment)
> 

> [!WARNING]
> 
> Valgrind crashes if linked using gold (see bug) Valgrind:<br />
> ```
> mmap(0x400000, 241664) failed in UME with error 22 (Invalid argument). 
> Valgrind: this can be caused by executables with very large text, data or bss segments. 
> ```
> 
> Please make sure you don’t use gold as a linker before building **ThreadSanitizer**.
> 
