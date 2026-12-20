# Finding and Fixing a Race Condition with POSIX Threads

What happens when four threads try to update the same variable at the same time?

If each thread increments a shared counter 100,000 times, I would expect the final value to be 400,000. But when I run the program without synchronization, that is not necessarily what I get.

This is a small demonstration I use in Chapter 4 of CMSC 421 (Operating Systems) at UMBC. I put this repository together to show my students how they can walk someone through their work without publishing their entire implementation.

**Environment:** C, POSIX threads, GCC, Valgrind (Helgrind), Debian 12, Linux 5.15 (x86-64), QEMU.

## 1. What did I build?

I wrote a C program that creates four threads. Each thread is responsible for incrementing the same global counter 100,000 times. I first wanted to understand what happens when the threads access that variable without synchronization, and then how I could correct the behavior without removing concurrency from the program.

## 2. How did I design it?

The main thread creates all four worker threads before waiting for any of them to finish. Each worker executes the same loop and accesses the same global variable. Once all four workers have completed, the main thread reads the final value of the counter.

What I want you to pay attention to is where the counter lives. The threads belong to the same process and share its address space. Each thread has its own execution context and stack, but the global counter is shared. Waiting for the threads to finish with `pthread_join()` does not prevent them from interfering with one another while they are running.

Now think about what happens when a thread executes `shared_counter++`. Although it is one statement in C, it is not guaranteed to be an atomic operation. Conceptually, the thread reads the current value, adds one, and writes the result back.

Suppose the counter is 41 and two threads both read it before either writes back. Both calculate 42 and both store 42. We expected two increments, but the counter only increased once.

![Illustration of two threads performing overlapping read, increment, and write operations on a shared counter](docs/lost_update.svg)

This is the lost-update problem. I used a mutex to protect the shared counter. The four threads can still execute concurrently, but only one can execute the protected update at a time. I kept the critical section small because the rest of the work does not require access to the shared counter.

## 3. The hardest bug

The interesting part of this experiment was not simply that the counter returned the wrong value. It was that the program could also return the correct value while still containing a data race.

When I ran the unoptimized version five times, I got the following results:

```text
$ for i in 1 2 3 4 5; do ./race | tail -1; done
Actual value   = 262104
Actual value   = 270729
Actual value   = 308792
Actual value   = 278259
Actual value   = 238020
```

Each run produced a different value, even though the program was doing the same work. This was consistent with overlapping updates to the shared counter.

Now look at what happened when I enabled compiler optimization:

```text
$ gcc -O2 -pthread race.c -o race_O2
$ for i in 1 2 3 4 5; do ./race_O2 | tail -1; done
Actual value   = 400000
Actual value   = 400000
Actual value   = 400000
Actual value   = 400000
Actual value   = 400000
```

Did compiler optimization fix my race condition? No. An optimizer can combine repeated increments into a single addition, changing the memory-access pattern and reducing the opportunity for a visible lost update. The unsynchronized accesses still constitute a data race in C, which means the program has undefined behavior. Five correct results are not a guarantee of correctness.

I needed a way to investigate the accesses to shared memory rather than just the value that was printed. For that, I used Helgrind, Valgrind's thread-error detector.

```text
$ valgrind --tool=helgrind ./race_g
Possible data race during read of size 8 at 0x10C050 by thread #3
Locks held: none
   at 0x10918A: increment_worker (race.c:47)
...
This conflicts with a previous write of size 8 by thread #2
Locks held: none
   at 0x109195: increment_worker (race.c:47)
 Address 0x10c050 is 0 bytes inside data symbol "shared_counter"
```

Notice what Helgrind is telling me. Two different threads accessed the same memory location, at least one access was a write, and the accesses were not properly synchronized. It even identified the variable and the source location involved.

What makes this particular run interesting is that the program printed 400,000. If I had looked only at the output, I would have concluded that nothing was wrong.

This is the part I want my students to understand: when we work with concurrent programs, getting the expected output is not enough. We also need to understand why the program is correct and what guarantees that correctness when the order of execution changes.

## 4. Show me that it works

[Watch the 40-second demonstration](docs/demo.mp4). I run the original version, the synchronized version, and Helgrind on both so that you can compare their behavior.

After adding the mutex, I repeated the same experiment:

```text
$ for i in 1 2 3 4 5; do ./fix | tail -1; done
Actual value   = 400000
Actual value   = 400000
Actual value   = 400000
Actual value   = 400000
Actual value   = 400000
```

The counter now has the expected value in all five runs. But based on what I learned from the earlier experiment, I also wanted to check the synchronization itself.

```text
$ valgrind --tool=helgrind ./fix_g
Actual value   = 400000
ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 900012 from 7)
```

Helgrind reported no unsuppressed errors in this execution. That is additional evidence that the fix is working, not a formal proof that every possible execution is free of errors. The reason the counter update is protected is that all worker threads acquire the same mutex before accessing it, and the main thread reads the result after all workers have finished.

## 5. A small piece of my implementation

I do not need to show the entire program to explain the synchronization mechanism. The following excerpt is enough to illustrate how the shared counter is protected:

```c
static pthread_mutex_t lock = PTHREAD_MUTEX_INITIALIZER;

for (int i = 0; i < INCREMENTS_PER_THREAD; i++) {
    pthread_mutex_lock(&lock);
    shared_counter++;
    pthread_mutex_unlock(&lock);
}
```

The first line initializes a shared mutex. Before a worker updates the counter, it must acquire that mutex. If another thread already holds it, the worker cannot enter the critical section until it acquires the lock. The increment takes place while the mutex is held, and the worker releases it immediately afterward.

Why did I not protect the loop counter `i`? Each worker has its own local loop variable. There is no shared access to that variable, so it does not require this mutex.

This is one of the decisions I want students to be able to explain when they use synchronization: what exactly am I protecting, and why?

## 6. What would I do differently?

Now that I have corrected the race condition, I would look at performance. Do I really need to acquire and release a mutex 400,000 times?

In one timed experiment on my virtual machine, the unsynchronized version took 0.011 seconds and the synchronized version took 0.063 seconds. These are individual measurements, not a reliable benchmark, and the original version is not a correct implementation against which to measure speedup.

If only the final total is needed, I could give each thread its own local counter. After it finishes its work, each thread could acquire the mutex once and add its local result to the global counter. Instead of 400,000 lock acquisitions, there would be four. I would then test the revised design for both correctness and performance.

The first solution helped me understand how to protect shared data. The next step is to understand how much synchronization I actually need.

## 7. Skills

- C and POSIX threads (`pthread_create`, `pthread_join`)
- Shared memory, race conditions, and critical sections
- Mutex-based synchronization
- Debugging concurrent programs with Valgrind Helgrind
- GCC optimization and its effect on program behavior
- Linux and QEMU
- Evaluating correctness and synchronization overhead

---

*This repository is a documentation-based example for CMSC 421 students. It contains the design explanation, selected output, an illustrative code excerpt, and a demonstration rather than the complete implementation. Private source-code review may be arranged upon request.*
