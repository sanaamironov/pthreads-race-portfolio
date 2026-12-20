# Finding and Fixing a Lost-Update Race in Pthreads

Four threads each add 1 to the same counter 100,000 times. The total should be 400,000. Without a lock, it is not.

I built this repository as an example portfolio for my CMSC 421 Operating Systems students at UMBC. It follows the same sections I ask them to use. The program is the Chapter 4 shared-counter demo, written in C with POSIX threads and run on Debian 12 (Linux 5.15, x86_64) in a QEMU virtual machine.

Source available on request.

## The problem

A C program starts four threads, and every thread increments one global counter. The final count is wrong, and it is different on every run. The task is to explain why the count is wrong and to fix it while keeping all four threads running in parallel.

## The design

`main` starts all four threads before it joins any of them, so the threads run at the same time. Each thread runs the same loop on the same global variable. `main` reads the counter only after it has joined every thread.

The important detail is that `shared_counter++` is not one step. The CPU loads the value into a register, adds 1, and stores the result back. If two threads both load 41, both add 1, and both store 42, one increment is lost. This is a race condition: the result depends on the order in which the threads happen to run.

![Two threads interleave load, add, and store, and one increment is lost](docs/lost_update.svg)

The fix is a mutex around the increment and nothing else. The code between the lock and the unlock is the critical section, and only one thread at a time can be inside it. I kept only the shared update inside, so the threads wait for each other as little as possible.

## The hardest bug

The bug can hide. Compiled with `-O2`, the same program prints 400,000 on every run:

```
$ gcc -O2 -pthread race.c -o race_O2
$ for i in 1 2 3 4 5; do ./race_O2 | tail -1; done
Actual value   = 400000
Actual value   = 400000
Actual value   = 400000
Actual value   = 400000
Actual value   = 400000
```

Compiled without optimization, it is wrong on every run:

```
$ for i in 1 2 3 4 5; do ./race | tail -1; done
Actual value   = 262104
Actual value   = 270729
Actual value   = 308792
Actual value   = 278259
Actual value   = 238020
```

The race is still there at `-O2`. The compiler replaces each thread's loop with a single addition, so the window in which two threads collide becomes too small to hit. A correct answer on five runs does not prove the code is correct.

To show that the race is real, I ran the program under Valgrind's thread checker, helgrind. It names the line and the variable:

```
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

Under helgrind, this run printed the correct total of 400,000. Helgrind still reported the race, because it checks whether a lock is held at each access to shared memory. It does not check the answer.

This is the point I want students to take from this example: test a concurrency fix with a tool that checks the rule, no shared access without a lock, and not only with the output.

## Proof it works

[Demo video, 40 seconds: the race version, the fixed version, then helgrind on both](docs/demo.mp4)

The fixed version, five runs:

```
$ for i in 1 2 3 4 5; do ./fix | tail -1; done
Actual value   = 400000
Actual value   = 400000
Actual value   = 400000
Actual value   = 400000
Actual value   = 400000
```

Helgrind on the fixed version:

```
$ valgrind --tool=helgrind ./fix_g
Actual value   = 400000
ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 900012 from 7)
```

## Code excerpt

```c
static pthread_mutex_t lock = PTHREAD_MUTEX_INITIALIZER;

for (int i = 0; i < INCREMENTS_PER_THREAD; i++) {
    pthread_mutex_lock(&lock);
    shared_counter++;
    pthread_mutex_unlock(&lock);
}
```

- Line 1 creates one mutex that guards `shared_counter`. `PTHREAD_MUTEX_INITIALIZER` starts it unlocked, so no separate init call is needed.
- Line 4: a thread that reaches the lock while another thread holds it waits here.
- Line 5 is the critical section. Only one thread at a time can be between the lock and the unlock, so no two threads can interleave the load, add, and store.
- Line 6 releases the lock, and the next waiting thread can enter.
- The loop counter `i` stays outside the lock. Each thread has its own `i`, so it is not shared and does not need protection.

## What I would do differently

The fix is correct, but it is slow. Locking and unlocking 400,000 times took 0.063 seconds, against 0.011 seconds for the broken version, in one timed run on the VM. A better design gives each thread its own local total and locks once at the end to add that total to the shared counter. The answer is the same, and the program takes four locks instead of 400,000.

## Skills

POSIX threads, mutexes, race conditions, C, gcc optimization levels, Valgrind helgrind, Linux, QEMU
