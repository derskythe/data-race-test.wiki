> [!WARNING]
>
> **Please HELP!!!**<br />
> 
> Reader, we need your help! We want to collect an exhaustive and well annotated list of links to all materials related to race detection.
>

# Race detectors

## Intel Thread Checker
        
:heavy_check_mark: Pure happens-before race detector, available on both Windows and Linux<br />
:heavy_check_mark: Supports annotations<br />
:heavy_check_mark: Supports both compile-time and run-time instrumentation <br />
:heavy_check_mark: [Product homepage](https://www.intel.com/content/www/us/en/developer/tools/oneapi/inspector.html#gs.fxab24) <br />
:heavy_check_mark: Available for download the Linux version for noncommercial use <br />
:heavy_check_mark: A couple of papers are available:<br />
* [U. Banerjee, B. Bliss, Z. Ma, and P. Petersen - A theory of data race detection](https://dl.acm.org/doi/10.1145/1147403.1147416)
* [U. Banerjee, B. Bliss, Z. Ma, and P. Petersen - Unraveling Data Race Detection in the Intel® Thread Checker](https://sites.cs.ucsb.edu/~arch/spr07seminar/papers/UnravelingDataRace.pdf) 

## Sun Thread Analyzer

:heavy_check_mark: Hyrbid race detector, available on Solaris, SuSE Linux Enterprise Server 9 and the Red Hat Enterprise Linux 4<br />
:heavy_check_mark: Supports annotations ([documentation](https://docs.oracle.com/cd/E19205-01/820-0619/820-0619.pdf))<br />
:heavy_check_mark: Requires compile-time instrumentation
      
## Helgrind

:heavy_check_mark: Pure happens-before race detector (since 3.4), available on Linux and Mac<br />
:heavy_check_mark: Doesn't support annotations (as of August 14, work in progress)<br />
:heavy_check_mark: Based on Valgrind run-time instrumentation framework<br />
:heavy_check_mark: Open sourced as a part of Valgrind ([download](https://valgrind.org/downloads/), [manual](https://valgrind.org/docs/manual/hg-manual.html))

## DRD

:heavy_check_mark: Pure happens-before race detector, available on Linux and Mac<br />
:heavy_check_mark: Annotations are (partly?) supported (as of August 14, work in progress)<br />
:heavy_check_mark: Based on Valgrind run-time instrumentation framework<br />
:heavy_check_mark: Open sourced as a part of Valgrind ([download](https://valgrind.org/downloads/), [manual](https://valgrind.org/docs/manual/drd-manual.html))

## MTRAT/MSDK

:heavy_check_mark: IBM's Race detector for Java<br />
:heavy_check_mark: [Article](https://dl.acm.org/doi/10.1145/1639622.1639627)

## Lamport's paper

:heavy_check_mark: [L. Lamport, Time, clocks, and the ordering of events in a distributed system](https://dl.acm.org/doi/pdf/10.1145/359545.359563) 

## Eraser

:heavy_check_mark: Lockset-based race detector<br />
:heavy_check_mark: [S. Savage , M. Burrows , G. Nelson , P. Sobalvarro, T. Anderson - Eraser: a dynamic data race detector for multithreaded programs](https://dl.acm.org/doi/10.1145/265924.265927)

## ThreadSanitizer

:heavy_check_mark: Valgrind-based race detector
<br />
:heavy_check_mark: Supports both hybrid and pure happens-before modes, available on Linux and Mac
<br />
:heavy_check_mark: Support annotations
<br />
:heavy_check_mark: Based on Valgrind run-time instrumentation framework
<br />
:heavy_check_mark: Open sourced (download instructions, manual)
<br />
:heavy_check_mark: Paper presented at [WBIA'09](http://pintool.org/wbia09.pdf), pages [62-71](https://dl.acm.org/doi/10.1145/1791194.1791203#bibliography)

# Articles on race detection

* [ConMem: Detecting Severe Concurrency Bugs through an Effect-Oriented Approach](https://pages.cs.wisc.edu/~shanlu/paper/asplos184-zhang.pdf). Wei Zhang, Chong Sun, and Shan Lu. 15th International Conference on Architecture Support for Programming Languages and Operating Systems (ASPLOS'10)
* [Conflict Exceptions: Simplifying Concurrent Language Semantics with Precise Hardware Exceptions for Data-Races](http://www.cs.washington.edu/homes/luisceze/publications/isca173-lucia.pdf) — fast race detection which requires hardware support
* [Adversarial Memory for Detecting Destructive Races](http://slang.soe.ucsc.edu/cormac/papers/pldi10.pdf) -- automatically checking if a race is benign or harmful
* [Effective Data-Race Detection for the Kernel](http://www.usenix.org/events/osdi10/tech/full_papers/Erickson.pdf). John Erickson, Madanlal Musuvathi, Sebastian Burckhardt, and Kirk Olynyk, Microsoft Research. — Using hardware break points and watch points to detect races at run-time. As ingenious as it is simple!

# General bug-finding links

* [A Few Billion Lines of Code Later: Using Static Analysis to Find Bugs in the Real World](https://cacm.acm.org/research/a-few-billion-lines-of-code-later/) <br />
Extremely entertaining reading about the "Coverity" static analysis tool.

# High-Level Data Races

* [High-Level Data Races. Cyrille Artho, Klaus Havelund, Armin Biere](https://fmv.jku.at/papers/ArthoHavelundBiere-STVR-13-4-2003.pdf)<br />
Continuation Eraser approach. Basic examination object is set of access to variables near lock. Intersect of this sets for same lock produced view of variables - one of basic definition in this paper. Unhappily, this algorithm doesn't help us in First motivational example. It's cover Inconsistent state. By the way, article describe high level data-race occurred in NASA spacecraft controller. Algorithm described in **Section 3** and occupy only one page.<br />
**Large number of false positives** on the real-world applications state in MUVI paper. Implementation name is **Java PathExplorer**.

* [MUVI: Automatically Inferring Multi-Variable Access Correlations and Detecting Related Semantic and Concurrency Bugs. Shan Lu, Soyeon Park, Chongfeng Hu, Xiao Ma, Weihang Jiang Zhenmin Li, Raluca A. Popa, Yuanyuan Zhou](https://people.eecs.berkeley.edu/~raluca/MUVI.pdf)<br />
Multi-Variable Race Detection. Introduce model of variable correlations basic on static analyse. Defines correlate-metrics in a source code. This approach can auto-determine correlated variables in reasonably mature programs. MUVI can generate annotation for other race detectors. Also develop multi-variable variant of lock-set and happens-before algorithms.<br />
Number of **false-positives is comparable with true-bugs** (_13 false vs 8 true_).

* [Randomized Active Atomicity Violation Detection in Concurrent Programs. Chang-Seo Park, Koushik Sen](https://parlab.eecs.berkeley.edu/sites/all/parlab/files/Randomized%20Active%20Atomicity%20Violation%20Detection%20in%20Concurrent%20Programs.pdf)<br />
Suggest use own randomized scheduler with different seeds. If annotated **atom** blocks interleaving then report existing atomicity violation. With stored seed it's easy to reproduce violation case.<br />
Number of **false-positives is comparable with true-bugs** (_7 false vs 14 true_). Author's Implementation for Java named **AtomFuzzer** (_only prototype_).

* [CTrigger: Exposing Atomicity Violation Bugs from Their Hiding Places. Soyeon Park, Shan Lu, Yuanyuan Zhou](https://pages.cs.wisc.edu/~shanlu/paper/asplos092-zhou.pdf)<br />
Suggest two-phase algorithm to find **Unserializable Interleavings**. First phase identify target interleavings by 3 steps. Second phase - controlled testing, if exists bug. Generally approach same with **Randomized Active Atomicity Violation Detection in Concurrent Programs**: tricky scheduler. But unlikely previous work, **CTrigger can identify potential dangerous regions without annotations**, base on definition of Unserializable Interleavings.

* [AVIO: Detecting Atomicity Violations via Access Interleaving Invariants. Shan Lu, Joseph Tucek, Feng Qin and Yuanyuan Zhou](https://www.cs.purdue.edu/homes/xyzhang/fall07/Papers/avio.pdf)<br />
Like CTrigger main idea of paper is automatically define atomicity regions, named Access Interleaving Invariants. Program running with same input about 100 times. Remember pairs of instruction from same thread without interleaving. And suggest they atomicity. After learning phase, information about atomicity regions can used for finding atomicity violations.<br />
Produce **a lot of false-positives** (_16 false vs 4 true_).

* [Finding stale-value errors in concurrent programs. M. Burrows and K. R. M. Leino](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/12/krml107.pdf).<br />
Suggest use instrumentation for add for every local variable `t` boolean `stale_t` variable. Support invariant: `stale_t` is true if and only if the value of `t` is considered stale. For every read t `assert(!stale_t)` must passed, over wise we report stale-value error. Also bring in two other subsidiary invariants. Approach has problems with multi-locks.<br />
Produce **many false-positives** (_43 false alarm vs 4 true bugs_).

* [Atom-Aid: Detecting and Surviving Atomicity Violations. Brandon Lucia](https://homes.cs.washington.edu/~luisceze/publications/lucia-atomaid.pdf) <br />
Asseverates typical atomicity violation ranges from 500 to 750 dynamic instructions. Suggest sophisticated united code in chucks size about 2000. Thereby potentially atomicity violation regions are hidden in the same chunk. Chucks executes atomically and in isolation. Based on implicit atomicity systems (BulkSC, Atomic Sequence Ordering, Implicit Transactions).<br />
**Hiding 99% of real atomicity violations** (_Apache, MySQL, XMMS_).

* [Type and Effect System for Atomicity. Cormac Flanagan, Shaz Qadeer](http://web.cs.ucla.edu/~harryxu/courses/253/sp2013/papers/pldi03.pdf) <br />
Introduced (static?) atomicity proof system. Demanded atomic annotations. Determined, when we can swap two adjacent instructions (For example: `lock.acquire()` - right mover, `lock.release()` - left mover). To check annotated method X system alternates X's instruction with another abstract instructions and tries bring to bay all X's instruction to makes they adjacent.<br />
Found new atomicity violations in `java.lang.StringBuffer` and `java.lang.String`. (JDK 1.4)

* [Kivati: Fast Detection and Prevention of Atomicity Violations. Lee Chew, David Lie](https://security.csl.toronto.edu/papers/chew-eurosys2010-web.pdf) <br />
Static DFA analyse determines pairs of consecutive memory access and define this section atomic. For DFA uses CIL (Intermediate Language and Tools for Analysis and Transformation of C Programs) framework. In runtime checks atomicity of region. <br />
**Low overhead (18 - 30 %)**. Affirm **founding 11 known bugs in 5 real** applications. To determine atomicity violations in runtime, uses watchpoints (_implementation on x86_).

* [Static Detection of Atomicity Violations in Object-Oriented Programs. Christoph von Praun and Thomas R. Gross Continuation PathExplorer view consistency approach (paper "High-Level Data Races. Cyrille Artho, Klaus Havelund, Armin Biere")](https://citeseerx.ist.psu.edu/document?repid=rep1&type=pdf&doi=58989cc3c290cb7f4c4fbbc53ee83647e534d95d) <br /> 
Introduce new definition - method consistency. Just extends it to accommodate the scope of methods as consistency criterion.<br />
Author are honest: paper contains two examples, where algorithm gets wrong result: **false positive and false negative**.

* [Runtime Analysis of Atomicity for Multithreaded Programs. Liqiang Wang and Scott D. Stoller](https://www3.cs.stonybrook.edu/~stoller/papers/runtime-atomicity-TSE-2006.pdf) <br />
Describes and comparisons different algorithms. Consider two analyse approaches for atomicity violation (and well-known happens-before and lockset for data races): **REDUCTION-BASED ALGORITHM** (online and offline), **BLOCK-BASED ALGORITHM** (runtime). First is improvement of **Lipton reduction**. Simple static analyse, demands user annotations about transaction regions. Second algorithm is just finding suspicious patterns in runtime instructions. <br />
**Seems like this approach more closed to race detection**.

* [How to miscompile programs with “benign” data races, Hans-J. Boehm](https://www.usenix.org/legacy/event/hotpar11/tech/final_files/Boehm.pdf) <br />
The paper shows that all kinds of C or C++ source-level `benign` races discussed in the literature can in fact lead to incorrect execution as a result of perfectly reasonable compiler transformations, or when the program is moved to a different hardware platform. Thus, there is no reason to believe that a currently working program with `benign races` will continue to work when it is recompiled. Perhaps most surprisingly, this includes even the case of potentially concurrent writes of the same value by different threads.
