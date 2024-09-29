## Introduction

Various detectors of data races, such as 

* [Helgrind](https://valgrind.org/docs/manual/hg-manual.html), 
* [DRD](https://valgrind.org/docs/manual/drd-manual.html), 
* [Intel Parallel Inspector](https://www.intel.com/content/www/us/en/developer/tools/oneapi/inspector.html), 
* [Sun Studio Thread Analyzer](https://docs.oracle.com/cd/E19205-01/820-0619/index.html) or 
* **ThreadSanitizer**

<br />
rely on their ability to intercept and interpret synchronization events of the analyzed program.<br />
For example, all these race detectors know the semantics of `pthread_mutex_lock` and similar functions.<br />
However, it is hard or impossible to interpret raw atomic instructions as synchronization <br />
(e.g. treating every compare-and-exchange instruction or every instruction with lock prefix as a synchronization event<br />
will make the analysis very slow and conservative).<br />
<br />

One of the most frequent patterns of lock-free synchronization is _atomic reference counting_. 

```C++
class RefCounted {
public:
    Ref() 
    { 
        AtomicIncrement(&ref); 
    }

    Unref() 
    { 
        if (AtomicDecrement(&ref_) == 0) 
        { 
            delete this; 
        }
    }

private:
    AtomicInt ref_;
}
```

In order to avoid false warnings, race detectors need to understand that the reference counting implements correct synchronization.<br />
Namely, the tools need to understand that every event occurred before the decrement happens-before the events that occur after the reference counter became zero.<br />

With the `DynamicAnnotations` the most straightforward way to explain this to the tool is to annotated the code of `Unref()`:

```C++
Unref() 
{ 
    ANNOTATE_HAPPENS_BEFORE(&ref_); 
    if (AtomicDecrement(&ref_) == 0) 
    { 
        ANNOTATE_HAPPENS_AFTER(&ref_); 
        delete this; 
    } 
}
```

This syntax is supported by 
* **ThreadSanitizer**, 
* [Helgrind](https://valgrind.org/docs/manual/hg-manual.html), 
* [DRD](https://valgrind.org/docs/manual/drd-manual.html) (though they currently require different header files to be included).

<BR />

The [Intel Parallel Inspector](https://www.intel.com/content/www/us/en/developer/tools/oneapi/inspector.html) supports equivalent callbacks:<br />
* `itt_notify_sync_releasing(void*)` and 
* `itt_notify_sync_acquired(void*)`.
<br />

The [Sun Studio Thread Analyzer](https://docs.oracle.com/cd/E19205-01/820-0619/index.html) [supports](https://docs.oracle.com/cd/E19205-01/820-0619/6ncbk8g7m/index.html) 
* `tha_notify_sync_post_begin(id)`
* `tha_notify_sync_post_end(id)`
* `tha_notify_sync_wait_begin(id)`
* `tha_notify_sync_wait_end(id)`.
<br />

## Reference counting in `basic_string<>` (`libstdc++`)

Reference counting in C++ `string<>` ([libstdc++](https://gcc.gnu.org/onlinedocs/libstdc++/libstdc++-html-USERS-4.4/a01068.html#l00224)) is implemented in the following way: 

```C++
_M_dispose(const _Alloc& __a) 
{ 
    //... 
    if (__gnu_cxx::__exchange_and_add_dispatch(&this->_M_refcount, -1) <= 0) 
        _M_destroy(__a); 
} // XXX MT
```

This is the correct and the most common way of implementing atomic reference counting. The problem is that the race detectors do no understand it because `__gnu_cxx::__exchange_and_add_dispatch` ends up compiling into one atomic instruction.
<br />
Generally, race detectors can not distinguish when such atomic instructions are used for decrementing reference counters or when they are used for other purposes<br />
(e.g. maintaining a thread-safe counter which is not used to synchronize anything but itself).

> [!IMPORTANT]
> 
> NEW: As of Aug 13, 2010, `libstdc++` contains the annotations for race detectors.<br />
> See [https://gcc.gnu.org/onlinedocs/libstdc++/manual/debug.html]() and [http://gcc.gnu.org/bugzilla/show_bug.cgi?id=45276](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=45276)
> 

## Reference counting in foo

> [!NOTE]
>
> **TODO:**<br />
> Please fill this section if you know about atomic reference counting in other common libraries.<br />
>
> _Proposal for library developers_

If you develop or maintain any widely used C/C++ library which works in multi-threaded context, it is in your best interest to support dynamic race detectors.<br />
<br />
If you library does not itself use synchronization, or if it uses only standard `pthread_*` functions, you don't need to do anything else.<br />
If your library does use some custom synchronization based on atomic instructions, we ask you to help the race detectors understand this code.<br />
<br />
In many cases, the simplest way to explain custom synchronization to the race detectors is to use `DynamicAnnotations` (as shown above) or equivalent [Helgrind client requests](https://valgrind.org/docs/manual/hg-manual.html#hg-manual.client-requests),<br />
but we expect that for some libraries this will be unacceptable due to additional dependency.

## How to try

You can try **ThreadSanitizer** yourself and see what reports appear due to unannotated reference counting.<br />

### Get **ThreadSanitizer**

Assumes you are on x86_64 Linux. Tested on Ubuntu 8.04

```bash
wget https://build.chromium.org/buildbot/tsan/binaries/tsan-r2280-amd64-linux-self-contained.sh
cp tsan-r2280-amd64-linux-self-contained.sh tsan.sh 
chmod +x tsan.sh 
```

> [!CAUTION]
>
> I didn't find a correct URL<br />
> 
> Please see a latest tutorial how to build from sources: https://github.com/google/sanitizers/wiki/ThreadSanitizerDevelopment
> 


## Build the example and run it under **ThreadSanitizer**.

```bash
cat > string_test.cc << EOF
#include <iostream>
#include <pthread.h>
#include <pthread_mutex.h>
#include <string>

using namespace std;

string *s;

pthread_mutex_t mu;
pthread_cond_t cv;
int done = 0;

void Thread(void)
{
    string x = *s;

    // calls _M_refcopy().
    pthread_mutex_lock(&mu);
    done++;
    pthread_cond_signal(&cv);
    pthread_mutex_unlock(&mu); // x is destructed, calls _M_dispose
}

const int kNThreads = 3;

int main()
{
    s = new string("foo");
    pthread_t t[kNThreads];
    pthread_mutex_init(&mu, 0);
    pthread_cond_init(&cv, 0);

    // start threads.
    for (int i = 0; i < kNThreads; i++)
    {
        pthread_create(&t[i], 0, Thread, 0);
    }

    // wait for threads to copy 's', but don't wait for threads to exit.
    pthread_mutex_lock(&mu);
    while (done != kNThreads)
    {
        pthread_cond_wait(&cv, &mu);
    }
    pthread_mutex_unlock(&mu);

    // s has been copied few times, now delete it.
    // Last of the destructors (either here ot in Thread() will call _M_destroy).
    delete s;
    // calls _M_dispose.
}
EOF 
/usr/bin/g++ -g -lpthread string_test.cc ./tsan.sh ./a.out
```

<details>
<summary>The following is the same code, but with highlighting</summary>

```C++

#include <iostream>
#include <pthread.h>
#include <pthread_mutex.h>
#include <string>

using namespace std;

string *s;

pthread_mutex_t mu;
pthread_cond_t cv;
int done = 0;

void Thread(void)
{
    string x = *s;

    // calls _M_refcopy().
    pthread_mutex_lock(&mu);
    done++;
    pthread_cond_signal(&cv);
    pthread_mutex_unlock(&mu); // x is destructed, calls _M_dispose
}

const int kNThreads = 3;

int main()
{
    s = new string("foo");
    pthread_t t[kNThreads];
    pthread_mutex_init(&mu, 0);
    pthread_cond_init(&cv, 0);

    // start threads.
    for (int i = 0; i < kNThreads; i++)
    {
        pthread_create(&t[i], 0, Thread, 0);
    }

    // wait for threads to copy 's', but don't wait for threads to exit.
    pthread_mutex_lock(&mu);
    while (done != kNThreads)
    {
        pthread_cond_wait(&cv, &mu);
    }
    pthread_mutex_unlock(&mu);

    // s has been copied few times, now delete it.
    // Last of the destructors (either here ot in Thread() will call _M_destroy).
    delete s;
    // calls _M_dispose.
}
```


</details>


You should get the following race report (false warning):

```bash
==14051== WARNING: Possible data race during write of size 8 at 0x421F040: {{{ 
==14051== T0 (locks held: {}): 
==14051== #0 operator delete(void*) /b/slave/full_linux_build/build/tsan/ts_valgrind_intercepts.c:495 
==14051== #1 std::basic_string<char, std::char_traits<char>, std::allocator<char> >::~basic_string() /usr/lib/libstdc++.so.6.0.9 
==14051== #2 main /tmp/refc/string_test.cc:40 
==14051== Concurrent read(s) happened at (OR AFTER) these points: 
==14051== T1 (locks held: {}): 
==14051== #0 std::basic_string<char, std::char_traits<char>, std::allocator<char> >::~basic_string() /usr/lib/libstdc++.so.6.0.9 
==14051== #1 Thread(void*) /tmp/refc/string_test.cc:18 
==14051== #2 ThreadSanitizerStartThread /b/slave/full_linux_build/build/tsan/ts_valgrind_intercepts.c:607 
==14051== T2 (locks held: {}): 
==14051== #0 std::basic_string<char, std::char_traits<char>, std::allocator<char> >::~basic_string() /usr/lib/libstdc++.so.6.0.9 
==14051== #1 Thread(void*) /tmp/refc/string_test.cc:18 
==14051== #2 ThreadSanitizerStartThread /b/slave/full_linux_build/build/tsan/ts_valgrind_intercepts.c:607 
==14051== T3 (locks held: {}): 
==14051== #0 std::basic_string<char, std::char_traits<char>, std::allocator<char> >::~basic_string() /usr/lib/libstdc++.so.6.0.9 
==14051== #1 Thread(void*) /tmp/refc/string_test.cc:18 
==14051== #2 ThreadSanitizerStartThread /b/slave/full_linux_build/build/tsan/ts_valgrind_intercepts.c:607 
==14051== Location 0x421F040 is 16 bytes inside a block starting at 0x421F030 of size 28 allocated by T0 from heap: 
==14051== #0 operator new(unsigned long) /b/slave/full_linux_build/build/tsan/ts_valgrind_intercepts.c:425 
==14051== #1 std::string::_Rep::_S_create(unsigned long, unsigned long, std::allocator<char> const&) /usr/lib/libstdc++.so.6.0.9 
==14051== #2 ???//usr/lib/libstdc++.so.6.0.9 /usr/lib/libstdc++.so.6.0.9 
==14051== #3 std::basic_string<char, std::char_traits<char>, std::allocator<char> >::basic_string(char const*, std::allocator<char> const&) /usr/lib/libstdc++.so.6.0.9 
==14051== #4 main /tmp/refc/string_test.cc:25 
==14051== }}}
```
