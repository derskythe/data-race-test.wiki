# Introduction

**ThreadSanitizer** is a Valgrind-based detector of data races. This page is about **ThreadSanitizer** version 1. For the new (and better supported) version go to https://github.com/google/sanitizers <br />
**ThreadSanitizer** (aka `TSan`, not **Thread Sanitizer**) is a data race detector for `C/C++` programs. The paper was presented at WBIA'09: [PDF](https://dl.acm.org/doi/10.1145/1791194.1791203#bibliography)<br />
<br />

| :computer:                             | :alembic:                                                                                                                             |
|:---------------------------------------|:--------------------------------------------------------------------------------------------------------------------------------------|
| Linux and Mac versions                 | Are based on **[Valgrind](https://valgrind.org/docs/manual/manual.html)**                                                             |
| Windows version                        | Is based on **[PIN](https://www.intel.com/content/www/us/en/developer/articles/tool/pin-a-dynamic-binary-instrumentation-tool.html)** |
<br />

ThreadSanitizer is similar to [Helgrind](https://valgrind.org/docs/manual/hg-manual.html) in many ways, but it also has several differences. The instrumentation code is partially taken from Helgrind; but the race detection machinery is absolutely new (the code is written in C++).
<br />

The source code is published under `BSD-like licence` (except for Valgrind-related modules which are `GPLv2+`).
<br />

ThreadSanitizer is being actively developed and used at [Google](http://www.google.com/)
<br />

See also:
* ThreadSanitizer Algorithm 
* MemoryUsage 
* ThreadSanitizer Suppressions 
* ThreadSanitizer Ignores 
* ThreadSanitizer VsOthers 
* Understanding ThreadSanitizerReports 
* RacecheckUnittest 
* DynamicAnnotations 
* RaceCheckerClass 
* RaceDetectionLinks: links to other materials related to race detection 
* PopularDataRaces 
* ThreadSanitizer Offline: offline race detector 
* ThreadSanitizer Pin: [PIN](https://www.intel.com/content/www/us/en/developer/articles/tool/pin-a-dynamic-binary-instrumentation-tool.html)-based variant

_Contacts:_ **data-race-test(#)googlegroups.com**

# How to get

You may download the pre-built binaries from the **ThreadSanitizer** BuildBot<br />
If you want to build **ThreadSanitizer** youself, refer to Building **ThreadSanitizer**.<br />

**ThreadSanitizer** is supported on the following platforms: 
* Linux x86_64 and x86. Tested on Ubuntu 8.04 and 9.10. 
* Darwin i386 (MacOS X 10.5). 
* Windows i386 (Tested on 7, Vista and XP) 
* In progress: 
* ARM Linux

# Using **ThreadSanitizer** on Linux and Mac

Just like any other Valgrind-based tool: 
```bash
valgrind [valgrind options] --tool=tsan [--tsan-options] your/program [program options]
```
or (if you are using the self-contained binary): 
```bash
tsan.sh [--tsan-options] your/program [program options]
```

# Using **ThreadSanitizer** on  Windows

Run **ThreadSanitizer** like this (assuming you unpacked it in `C:`): 

```console
C:\tsan-x86-windows\tsan.bat [--tsan-options] -- your\program.exe [program options]
```

# Command line flags

**ThreadSanitizer** can work in different modes that affect accuracy (number of detected bugs, number of false reports) and speed.

| Flag name                      | Default           | Description                                                                                                                                                                                                     | 
|:-------------------------------|:------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `--keep-history=0/1`           | `1`               | Keep the history of the previous accesses. By default, the stack traces of concurrent accesses are almost precise                                                                                                |
| `--hybrid=yes/no`              | `no`              | Act as a hybrid detector (PureHappensBeforeVsHybrid)                                                                                                                                                            |
| `--free-is-write=yes/no`       | `no`              | Treat `free()`/`delete`/`...` as a memory access (write), thus reporting races between `free()` and other memory accesses. On by default since release 2273                                                     |
| `--log-file=filename`          | `""`              | Dump the output to `filename`. If empty dump to `stderr`                                                                                                                                                        |
| `--color`                      | `no`              | Add colors to the output using ANSI escape codes                                                                                                                                                                | 
| `--show-pc`                    | `no`              | Show program counter in the stack traces                                                                                                                                                                        | 
| `--announce-threads`           | `no`              | Show the stack traces of thread creation                                                                                                                                                                        | 
| `--fullpath-after=file_prefix` |                   | Remove `^.*file_prefix` from the printed file names. You may pass this flag several times                                                                                                                       |
| `--max-sid`                    | `8388608 (2^23)`  | This number of unique Segment IDs. The higher this number the better. This number can not be very small (<100000). The upper bound depends on the amount of available memory                                   |
| `--num-callers`                | `12`              | The size of the stack trace printed for the current access. Increasing this number does not affect performance                                                                                                  |
| `--num-callers-in-history`     | `10`              | The size of the stack trace stored for the concurrent accesses. Increasing this number improves the reports but increases the memory footprint and slows down the execution                                     | 
| `--sample-events=N`            | `0`               | If non zero, **ThreadSanitizer** will sample one of `2^N` events and at the end print the event profile. This options could be used together with **ThreadSanitizer** Ignores                                   |
<br />

> [!CAUTION]
>
> `--keep-history=1` <br /> 
> Setting this option to zero will make the tool run 10%-30% faster, but the concurrent accesses will not be printed
>

> [!WARNING]
> 
> `--max-sid` <br />
> This reflects the amount of memory allocated by ThreadSanitizer at startup <br />
> One Segment ID requires ~100 bytes of memory, so by default approximately 800M of memory is allocated
>

# Screenshot

**ThreadSanitizer**'s output viewed in Vim with syntax highlightning and the source code in the second window:

![ThreadSanitize's output viewed in Vim with syntax highlightning and the source code in the second window](https://github.com/user-attachments/assets/e0c5d629-b8ca-48c7-848e-51f1d7ff1bc7)
