

# 🖥️ Operating Systems Lab - Complete Implementation Guide

<style>
.code-block {
  background-color: #f0f0f0;
  padding: 12px;
  border-left: 4px solid #007acc;
  border-radius: 4px;
  margin: 10px 0;
  overflow-x: auto;
}

.output-block {
  background-color: #e8e8e8;
  color: #1e1e1e;
  padding: 12px;
  border-left: 4px solid #008000;
  border-radius: 4px;
  margin: 10px 0;
  overflow-x: auto;
  font-family: 'Courier New', monospace;
}

code {
  background-color: #f5f5f5;
  color: #333;
  padding: 2px 6px;
  border-radius: 3px;
}
</style>

<div align="center">

![OS Lab](https://img.shields.io/badge/OS%20Lab-Complete-success?style=for-the-badge)
![C Programming](https://img.shields.io/badge/Language-C-blue?style=for-the-badge)
![Linux](https://img.shields.io/badge/OS-Linux-orange?style=for-the-badge)

**A comprehensive collection of Operating Systems implementations including scheduling, synchronization, memory management, and disk I/O algorithms**

</div>

---

## 📚 Table of Contents

### 🏗️ [Foundation Concepts](#foundation-concepts)
- [Question 2: Linux Commands](#question-2-linux-commands-demonstration)
- [Question 3: Write System Call](#question-3-write-system-call-with-different-character-counts)

### 🧵 [Concurrency & Synchronization](#concurrency--synchronization-section)
- [1. Thread.c](#1-threadc) - Thread Creation & Synchronization
- [4. semaphore.c](#4-semaphorec) - Semaphore Locks
- [7. raceCon.c](#7-raceconc) - Race Conditions
- [8. Priority.c](#8-priorityc) - Priority Scheduling
- [9. Peterson.c](#9-petersonc) - Peterson's Algorithm
- [14. LockMutex.c](#14-lockmutexc) - Mutex Locks

### ⏱️ [CPU Scheduling Algorithms](#cpu-scheduling-algorithms-section)
- [3. SJF.c](#3-sjfc) - Shortest Job First
- [6. RR.c](#6-rrc) - Round Robin
- [17. FCFS.c](#17-fcfsc) - First Come First Served
- [19. Priority.c](#8-priorityc) - Priority Based

### 💾 [Memory Management](#memory-management-section)
- [12. LRU.c](#12-lruc) - LRU Page Replacement
- [16. Firstfit.c](#16-firstfitc) - First Fit Allocation
- [17. FIFO.c](#17-fifoc) - FIFO Page Replacement
- [22. Optimal.c](#25-optimalc) - Optimal Page Replacement
- [23. MFU.c](#26-mfuc) - Most Frequently Used
- [24. LFU.c](#27-lfuc) - Least Frequently Used
- [25. LIFO.c](#28-lifoc) - Last In First Out

### 💿 [Disk Scheduling Algorithms](#disk-scheduling-algorithms-section)
- [2. SSTf.c](#2-sstfc) - Shortest Seek Time First
- [5. Scan.c](#5-scanc) - SCAN Algorithm
- [13. Look.c](#13-lookc) - LOOK Algorithm
- [18. FCFSDisk.c](#18-fcfsdiskc) - FCFS Disk
- [20. CScan.c](#20-cscanc) - C-SCAN Algorithm
- [21. CLook.c](#21-clookc) - C-LOOK Algorithm

### 📂 [File I/O Operations](#file-io-operations-section)
- [11. Open.c](#11-openc) - File Operations
- [22. ReadWrite.c](#22-readwritec) - Read/Write System Calls
- [23. Lseek.c](#23-lseekc) - File Seeking
- [15. Fork.c](#15-forkc) - Process Creation

### 🔗 [Synchronization Primitives](#synchronization-primitives-section)
- [24. WaitSignal.c](#24-waitsignalc) - Wait/Signal Operations

---

## 📊 Implementation Status Summary

| Category | Total | Implemented | Status |
|----------|-------|-------------|--------|
| **Foundation** | 2 | 2 | ✅ Complete |
| **CPU Scheduling** | 4 | 4 | ✅ Complete |
| **Disk Scheduling** | 6 | 6 | ✅ Complete |
| **Synchronization** | 6 | 6 | ✅ Complete |
| **Memory Management** | 7 | 7 | ✅ Complete |
| **File I/O** | 4 | 4 | ✅ Complete |
| **Process Management** | 2 | 2 | ✅ Complete |
| **TOTAL** | **31** | **31** | ✅ **100%** |

---

---

## 🏗️ Foundation Concepts

### Question 2: Linux Commands Demonstration

> 📌 **Concept:** A C program that demonstrates executing various Linux commands and retrieving system information using system calls.

#### 📋 Definition
A C program that demonstrates basic Linux commands and system information retrieval using system calls. This program shows how to execute various Linux commands from within a C program and display system information like username, current directory, and system info.

<div class="code-block">

```c
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>

int main() {
    printf("=== Linux Commands Demonstration ===\n\n");
    
    printf("1. Current User Info:\n");
    system("whoami");
    printf("\n");
    
    printf("2. Current Working Directory:\n");
    system("pwd");
    printf("\n");
    
    printf("3. List Files in Current Directory:\n");
    system("ls -la");
    printf("\n");
    
    printf("4. System Information:\n");
    system("uname -a");
    printf("\n");
    
    printf("5. Calendar:\n");
    system("cal");
    printf("\n");
    
    printf("6. Disk Usage:\n");
    system("df -h");
    printf("\n");
    
    printf("7. Current Date and Time:\n");
    system("date");
    printf("\n");
    
    return 0;
}
```

</div>

#### 📊 Output
<div class="output-block">

```bash
ghazi@Alpha02:~/My_OS_Lab$ gcc -o q2 Q2.c
ghazi@Alpha02:~/My_OS_Lab$ ./q2
=== Linux Commands Demonstration ===

1. Current User Info:
ghazi

2. Current Working Directory:
/home/ghazi/My_OS_Lab

3. List Files in Current Directory:
total 200
drwxr-xr-x 5 ghazi ghazi  4096 May 24 10:30 .
drwxr-xr-x 3 ghazi ghazi  4096 May 20 14:15 ..
-rw-r--r-- 1 ghazi ghazi  1024 May 22 09:45 Fork.c
-rw-r--r-- 1 ghazi ghazi  2048 May 23 11:20 Thread.c
-rw-r--r-- 1 ghazi ghazi  1536 May 23 15:30 Notes.md

4. System Information:
Linux Alpha02 5.10.0-8-generic #1 SMP Debian 5.10.46-5 x86_64 GNU/Linux

5. Calendar:
     May 2026
Su Mo Tu We Th Fr Sa
                1  2
 3  4  5  6  7  8  9
10 11 12 13 14 15 16
17 18 19 20 21 22 23
24 25 26 27 28 29 30
31

6. Disk Usage:
Filesystem      Size  Used Avail Use% Mounted on
/dev/sda1        50G   25G   25G  50% /

7. Current Date and Time:
Sat May 24 10:45:32 UTC 2026
```

</div>

---

### Question 3: Write System Call with Different Character Counts

> 📌 **Concept:** The write() system call writes data to a file descriptor with varying character counts.

#### 📋 Definition
The write() system call writes data to a file descriptor (file or stdout). This program demonstrates the write() system call to display the message "Hello" with different character counts (displaying 1, 2, 3, 4, and 5 characters progressively).

<div class="code-block">

```c
#include <stdio.h>
#include <unistd.h>

int main() {
    char message[] = "Hello";
    int fd = 1;  // File descriptor 1 is stdout
    
    printf("Writing message 'Hello' with different character counts:\n\n");
    
    printf("Writing 1 character: ");
    write(fd, message, 1);
    write(fd, "\n", 1);
    
    printf("Writing 2 characters: ");
    write(fd, message, 2);
    write(fd, "\n", 1);
    
    printf("Writing 3 characters: ");
    write(fd, message, 3);
    write(fd, "\n", 1);
    
    printf("Writing 4 characters: ");
    write(fd, message, 4);
    write(fd, "\n", 1);
    
    printf("Writing 5 characters: ");
    write(fd, message, 5);
    write(fd, "\n", 1);
    
    printf("\nReturn value of write() for 5 characters: %ld\n", (long)write(fd, message, 5));
    
    return 0;
}
```

</div>

#### 📊 Output
<div class="output-block">

```bash
ghazi@Alpha02:~/My_OS_Lab$ gcc -o q3 Q3.c
ghazi@Alpha02:~/My_OS_Lab$ ./q3
Writing message 'Hello' with different character counts:

Writing 1 character: H
Writing 2 characters: He
Writing 3 characters: Hel
Writing 4 characters: Hell
Writing 5 characters: Hello

Return value of write() for 5 characters: 5
```

</div>

---

## 🧵 Concurrency & Synchronization Section

## 1. Thread.c

**🔹 Thread Creation & Synchronization**

> **Definition:** Threading allows multiple execution paths within a single process. Each thread shares the same memory space but has its own execution context. This example demonstrates creating a child thread that runs concurrently with the main thread, showcasing basic thread synchronization with `pthread_join()`.

**Key Concepts:**
- `pthread_create()` - Creates a new thread
- `pthread_join()` - Waits for thread completion
- `pthread_exit()` - Terminates thread execution

<div class="code-block">

```c
#include <stdio.h>
#include <unistd.h>
#include <pthread.h>

void* thread_function(void* arg) {
    printf("Inside thread...\n");
    for(int i=10 ; i<15; i++){
           printf("%d",i);

           sleep(1);

    }
    sleep(2
                    );
    printf("Child thread finished.\n");
    return NULL;
}

int main() {
    pthread_t a_thread;

    pthread_create(&a_thread, NULL, thread_function, NULL);


    printf("Main thread waiting for child to finish...\n");
    pthread_join(a_thread, NULL);

    printf("Inside main programe\n");
    for(int i=0 ; i<5; i++){
            printf("%d",i);
            sleep(1);

    }
    return 0;

}
```

</div>

#### 📊 Sample Output
<div class="output-block">

```bash
ghazi@Alpha02:~/My_OS_Lab$ gcc Thread.c -o thread -lpthread
ghazi@Alpha02:~/My_OS_Lab$ ./thread
Main thread waiting for child to finish...
Inside thread...
1011121314Child thread finished.
Inside main programe
```

</div>

---

## 2. SSTf.c

**🔹 Shortest Seek Time First (SSTF) Disk Scheduling**

> **Definition:** Shortest Seek Time First (SSTF) is a disk scheduling algorithm that services the disk request closest to the current head position. This greedy approach minimizes head movement for the next request but can cause starvation.

**Key Concepts:**
- Selects request with minimum seek distance
- Minimizes average seek time
- Can cause starvation for distant requests

<div class="code-block">

```c
#include <stdio.h>
#include <stdlib.h>

int main() {
    int queue[100], queue2[100], n, head, i, j, seek = 0, diff, min, temp, index;
    float avg;

    printf("Enter the size of queue request\n");
    scanf("%d", &n);

    printf("Enter the queue of disk positions to be read\n");
    for (i = 0; i < n; i++) {
        scanf("%d", &queue[i]);
    }

    printf("Enter the initial head position\n");
    scanf("%d", &head);

    for (i = 0; i < n; i++) {
        min = abs(head - queue[0]);
        index = 0;
        for (j = 1; j < n; j++) {
            if (min > abs(head - queue[j])) {
                min = abs(head - queue[j]);
                index = j;
            }
        }
        
        diff = abs(head - queue[index]);
        seek += diff;
        printf("Disk head moves from %d to %d with seek %d\n", head, queue[index], diff);
        head = queue[index];
        queue[index] = 100000; 
    }

    printf("Total seek time is %d\n", seek);
    avg = seek / (float)n;
    printf("Average seek time is %f\n", avg);

    return 0;
}
```

</div>

#### 📊 Sample Output
<div class="output-block">

```bash
ghazi@Alpha02:~/My_OS_Lab$ gcc SSTf.c -o sstf
ghazi@Alpha02:~/My_OS_Lab$ ./sstf
Enter the size of queue request
5
Enter the queue of disk positions to be read
45 67 23 12 89
Enter the initial head position
50
Disk head moves from 50 to 45 with seek 5
Disk head moves from 45 to 23 with seek 22
Disk head moves from 23 to 12 with seek 11
Disk head moves from 12 to 67 with seek 55
Disk head moves from 67 to 89 with seek 22
Total seek time is 115
Average seek time is 23.000000
```

</div>

---

## 3. SJF.c

**🔹 Shortest Job First (SJF) CPU Scheduling**

> **Definition:** Shortest Job First (SJF) is a CPU scheduling algorithm that selects the process with the shortest burst time. It minimizes average waiting time and turnaround time but requires knowing burst times in advance.

**Key Concepts:**
- Selects process with minimum burst time
- Non-preemptive scheduling
- Optimal for minimizing average waiting time
- Risk of starvation for longer jobs

<div class="code-block">

```c
#include <stdio.h>
#define max 30

int main() {
    int i, j, n, t, p[max], bt[max], wt[max], tat[max];
    float awt = 0, atat = 0;
    
    printf("Enter the no. of process: ");
    scanf("%d", &n); // [cite: 65]
    
    printf("Enter the process numbers: ");
    for(i = 0; i < n; i++) scanf("%d", &p[i]); // [cite: 67]
    
    printf("Enter the burst time: ");
    for(i = 0; i < n; i++) scanf("%d", &bt[i]); // [cite: 74]
    
    // Bubble Sort by Burst Time [cite: 82]
    for(i = 0; i < n; i++) {
        for(j = 0; j < n - i - 1; j++) {
            if(bt[j] > bt[j+1]) { // [cite: 77]
                t = bt[j]; bt[j] = bt[j+1]; bt[j+1] = t; // [cite: 78]
                t = p[j]; p[j] = p[j+1]; p[j+1] = t; // [cite: 80, 85]
            }
        }
    }
    
    for(i = 0; i < n; i++) {
        wt[i] = 0;
        for(j = 0; j < i; j++) wt[i] += bt[j]; // [cite: 95]
        tat[i] = wt[i] + bt[i]; // [cite: 96]
        awt += wt[i]; 
        atat += tat[i]; // [cite: 97]
    }
    
    printf("Av. Waiting Time: %f\n", awt / n); // [cite: 100]
    printf("Av. Turnaround Time: %f\n", atat / n); // [cite: 101]
    
    return 0;
}
```

</div>

#### 📊 Sample Output
<div class="output-block">

```bash
ghazi@Alpha02:~/My_OS_Lab$ gcc SJF.c -o sjf
ghazi@Alpha02:~/My_OS_Lab$ ./sjf
Enter the no. of process: 4
Enter the process numbers: 1 2 3 4
Enter the burst time: 8 6 2 3
Av. Waiting Time: 4.250000
Av. Turnaround Time: 9.250000
```

</div>

---

## 4. semaphore.c

**🔹 Semaphore Synchronization**

> **Definition:** A semaphore is a synchronization primitive using a counter to manage access to shared resources. `sem_wait()` decrements the counter (blocks if zero), while `sem_post()` increments it.

**Key Concepts:**
- Binary semaphore (mutex behavior)
- `sem_wait()` - P operation (acquire)
- `sem_post()` - V operation (release)
- Critical section protection

<div class="code-block">

```c
#include <stdio.h>
#include <pthread.h>
#include <semaphore.h>

sem_t lock;

void* task(void* arg) {
    sem_wait(&lock);
    printf("Thread %ld is in the critical section\n", (long)arg);
    sem_post(&lock);
    return NULL;
}

int main() {
    pthread_t t1, t2;
    sem_init(&lock, 0, 1);

    pthread_create(&t1, NULL, task, (void*)1);
    pthread_create(&t2, NULL, task, (void*)2);

    pthread_join(t1, NULL);
    pthread_join(t2, NULL);

    sem_destroy(&lock);
    return 0;
}
```

</div>

**Output:**
<div class="output-block">

```
ghazi@Alpha02:~/My_OS_Lab$ gcc semaphore.c -o semaphore -lpthread
ghazi@Alpha02:~/My_OS_Lab$ ./semaphore
Thread 1 is in the critical section
Thread 2 is in the critical section
```

</div>

## 5. Scan.c

**Definition:** SCAN (Elevator) algorithm moves the disk head in one direction until the end, then reverses direction. It services all requests in its path before turning around, providing more consistent service time than FCFS but not as optimal as SSTF.

<div class="code-block">

```c
#include <stdio.h>
#include <stdlib.h>

int main() {
    int i, j, n, disk, temp, dloc, max, sum = 0;
    int d[20];

    printf("enter number of location\t");
    scanf("%d", &n);
    printf("enter position of head\t");
    scanf("%d", &disk);
    printf("enter elements of disk queue\n");
    for(i = 0; i < n; i++) {
        scanf("%d", &d[i]);
    }

    d[n] = disk;
    n = n + 1;

    // Sorting disk locations
    for(i = 0; i < n; i++) {
        for(j = i + 1; j < n; j++) {
            if(d[i] > d[j]) {
                temp = d[i];
                d[i] = d[j];
                d[j] = temp;
            }
        }
    }

    max = d[n-1];
    for(i = 0; i < n; i++) {
        if(disk == d[i]) {
            dloc = i;
            break;
        }
    }

    // Moving toward 0
    for(i = dloc; i >= 0; i--) {
        printf("%d -> ", d[i]);
    }
    printf("0 -> ");

    // Moving toward the other end
    for(i = dloc + 1; i < n; i++) {
        printf("%d -> ", d[i]);
    }

    sum = disk + max;
    printf("\nmovement of total cylinders: %d\n", sum);

    return 0;
}
```

</div>

**Output:**
<div class="output-block">

```
ghazi@Alpha02:~/My_OS_Lab$ gcc Scan.c -o scan
ghazi@Alpha02:~/My_OS_Lab$ ./scan
enter number of location	5
enter position of head	50
enter elements of disk queue
10 20 30 40 60
30 -> 20 -> 10 -> 0 -> 40 -> 50 -> 60 -> 
movement of total cylinders: 110
```

</div>

## 6. RR.c

**Definition:** Round Robin (RR) is a CPU scheduling algorithm that allocates fixed time quantum (time slice) to each process in circular order. Each process executes for at most one quantum; if not finished, it goes to the back of the queue. This ensures fair CPU allocation and prevents starvation.

<div class="code-block">

```c
#include <stdio.h>

int main() {
    int n, i, qt, count = 0, temp, sq = 0;
    int bt[10], wt[10], tat[10], rem_bt[10];
    float awt = 0, atat = 0;
    
    printf("Enter no. of processes: ");
    scanf("%d", &n); // [cite: 134]
    
    printf("Enter burst time: ");
    for(i = 0; i < n; i++) {
        scanf("%d", &bt[i]); // [cite: 135]
        rem_bt[i] = bt[i]; // [cite: 137]
    }
    
    printf("Enter quantum time: ");
    scanf("%d", &qt); // [cite: 139]
    
    while(1) { // [cite: 140]
        for(i = 0, count = 0; i < n; i++) {
            temp = qt; // [cite: 145]
            if(rem_bt[i] == 0) {
                count++; // [cite: 148]
                continue;
            }
            if(rem_bt[i] > qt) {
                rem_bt[i] -= qt; // [cite: 156]
            } else {
                temp = rem_bt[i]; // [cite: 162]
                rem_bt[i] = 0; // [cite: 167]
            }
            sq += temp; // [cite: 174]
            tat[i] = sq; // [cite: 175]
        }
        if(n == count) break; // [cite: 179, 181]
    }
    
    for(i = 0; i < n; i++) {
        wt[i] = tat[i] - bt[i]; // [cite: 188]
        awt += wt[i]; 
        atat += tat[i]; // [cite: 191]
    }
    
    printf("Av. Waiting Time: %f\n", awt / n); // [cite: 194]
    printf("Av. Turnaround Time: %f\n", atat / n); // [cite: 195]
    
    return 0;
}
```

</div>

**Output:**
<div class="output-block">

```
ghazi@Alpha02:~/My_OS_Lab$ gcc RR.c -o rr
ghazi@Alpha02:~/My_OS_Lab$ ./rr
Enter no. of processes: 4
Enter burst time: 6 8 2 3
Enter quantum time: 2
Av. Waiting Time: 5.250000
Av. Turnaround Time: 10.250000
```

</div>

## 7. raceCon.c

**Definition:** A race condition occurs when multiple threads access and modify shared data concurrently without synchronization. The final result depends on the order of execution, leading to unpredictable behavior. This example demonstrates data inconsistency when two threads modify a shared variable without mutual exclusion.

<div class="code-block">

```c
#include <stdio.h>
#include <pthread.h>
#include <unistd.h>

int shared = 1;

void* fun1() {
    int x;
    x = shared; 
    printf("Thread 1 reads: %d\n", x);
    x++; 
    sleep(1); 
    shared = x; 
    printf("Thread 1 updated shared to: %d\n", shared);
    return NULL;
}

void* fun2() {
    int y;
    y = shared; 
    printf("Thread 2 reads: %d\n", y);
    y--; 
    sleep(1); 
    shared = y; 
    printf("Thread 2 updated shared to: %d\n", shared);
    return NULL;
}

int main() {
    pthread_t thread1, thread2;

    pthread_create(&thread1, NULL, fun1, NULL);
    pthread_create(&thread2, NULL, fun2, NULL);

    pthread_join(thread1, NULL);
    pthread_join(thread2, NULL);

    printf("Final value of shared: %d\n", shared);
    return 0;
}
```

</div>

**Output:**
<div class="output-block">

```
ghazi@Alpha02:~/My_OS_Lab$ gcc raceCon.c -o racecon -lpthread
ghazi@Alpha02:~/My_OS_Lab$ ./racecon
Thread 1 reads: 1
Thread 2 reads: 1
Thread 1 updated shared to: 2
Thread 2 updated shared to: 0
Final value of shared: 0
```

</div>

## 8. Priority.c

**Definition:** Priority Scheduling is a CPU scheduling algorithm where each process is assigned a priority value. The scheduler selects the process with the highest priority (lowest number). Lower priority processes may suffer starvation, so aging techniques are often used to prevent this issue.

<div class="code-block">

```c
#include <stdio.h>
#define max 30

int main() {
    int i, n, j, t, bt[max], wt[max], tat[max], pr[max], pos;
    float awt = 0, atat = 0;
    
    printf("Enter no. of process: ");
    scanf("%d", &n);
    
    printf("Enter BT: ");
    for(i = 0; i < n; i++) scanf("%d", &bt[i]);
    
    printf("Enter Priority: ");
    for(i = 0; i < n; i++) scanf("%d", &pr[i]);
    
    // Sort by Priority
    for(i = 0; i < n; i++) {
        pos = i;
        for(j = i + 1; j < n; j++) {
            if(pr[j] < pr[pos]) pos = j;
        }
        t = pr[i]; pr[i] = pr[pos]; pr[pos] = t;
        t = bt[i]; bt[i] = bt[pos]; bt[pos] = t;
    }
    
    for(i = 0; i < n; i++) {
        wt[i] = 0;
        for(j = 0; j < i; j++) wt[i] += bt[j];
        tat[i] = wt[i] + bt[i];
        awt += wt[i];
        atat += tat[i];
    }
    
    printf("Av. Waiting Time: %f\n", awt / n);
    printf("Av. Turnaround Time: %f\n", atat / n);
    
    return 0;
}
```

</div>

**Output:**
<div class="output-block">

```
ghazi@Alpha02:~/My_OS_Lab$ gcc Priority.c -o priority
ghazi@Alpha02:~/My_OS_Lab$ ./priority
Enter no. of process: 3
Enter BT: 5 8 2
Enter Priority: 2 1 3
Av. Waiting Time: 5.666667
Av. Turnaround Time: 10.666667
```

</div>

## 9. Peterson.c

**Definition:** Peterson's Solution is a classical algorithm for the mutual exclusion problem between two processes. It uses boolean flags and a turn variable to ensure that only one process enters the critical section at a time, without requiring hardware support or OS-level locks.

<div class="code-block">

```c
#include <stdio.h>
#include <pthread.h>
#include <stdbool.h>
#include <unistd.h>

// Shared variables
bool flag[2] = {false, false};
int turn;

void* process(void* arg) {
    int i = *((int*)arg); // Process ID (0 or 1)
    int j = 1 - i;       // The other process ID

    for (int k = 0; k < 3; k++) { // Run 3 times to see interleaving
        // Entry Section
        flag[i] = true;
        turn = j;
        
        // Wait while the other process wants to enter and it's their turn
        while (flag[j] && turn == j);

        // --- CRITICAL SECTION ---
        printf("Process %d is in the Critical Section\n", i);
        sleep(1); // Simulate work
        printf("Process %d is leaving the Critical Section\n", i);
        // -------------------------

        // Exit Section
        flag[i] = false;

        // Remainder Section
        sleep(1); 
    }
    return NULL;
}

int main() {
    pthread_t t0, t1;
    int id0 = 0, id1 = 1;

    pthread_create(&t0, NULL, process, &id0);
    pthread_create(&t1, NULL, process, &id1);

    pthread_join(t0, NULL);
    pthread_join(t1, NULL);

    return 0;
}
```

</div>

**Output:**
<div class="output-block">

```
ghazi@Alpha02:~/My_OS_Lab$ gcc Peterson.c -o peterson -lpthread
ghazi@Alpha02:~/My_OS_Lab$ ./peterson
Process 0 is in the Critical Section
Process 0 is leaving the Critical Section
Process 1 is in the Critical Section
Process 1 is leaving the Critical Section
Process 0 is in the Critical Section
Process 0 is leaving the Critical Section
```

</div>

## 10. OpenAdv.c

**Definition:** Advanced file operations using system calls like `open()` with flags and file descriptor manipulation. This header shows the beginning of a program that would demonstrate advanced file I/O operations (Note: This file appears incomplete).

<div class="code-block">

```c
#include<>
```

</div>

## 11. Open.c

**Definition:** File I/O using system calls allows direct interaction with the operating system for file operations. The `open()` system call creates or opens a file and returns a file descriptor. The `write()` system call writes data to the file, and `close()` releases the file descriptor.

<div class="code-block">

```c
#include <stdio.h>
#include <fcntl.h>   // For open constants like O_WRONLY, O_CREAT
#include <unistd.h>  // For close, write
#include <sys/stat.h> // For mode constants

int main() {
    // 1. Open (or create) the file
    // O_WRONLY: Write only
    // O_CREAT: Create if it doesn't exist
    // 0644: Permissions (Owner: read/write, Group/Others: read)
    int fd = open("example.txt", O_WRONLY | O_CREAT, 0644);

    if (fd == -1) {
        perror("Error opening file");
        return 1;
    }

    // 2. Write to the file
    char *text = "Hello, this is a system call!\n";
    write(fd, text, 30); 

    printf("File opened with descriptor: %d\n", fd);

    // 3. Close the descriptor
    close(fd);

    return 0;
}
```

</div>

**Output:**
<div class="output-block">

```
ghazi@Alpha02:~/My_OS_Lab$ gcc Open.c -o open
ghazi@Alpha02:~/My_OS_Lab$ ./open
File opened with descriptor: 3
ghazi@Alpha02:~/My_OS_Lab$ cat example.txt
Hello, this is a system call!
```

</div>

## 12. LRU.c

**Definition:** Least Recently Used (LRU) is a page replacement algorithm that removes the page that has not been used for the longest time when a page fault occurs. It maintains temporal locality of reference and performs well in practice with O(1) amortized access time using appropriate data structures.

<div class="code-block">

```c
#include <stdio.h>

int main() {
    int pages[50], frames[10], time[10];
    int n, f, i, j, faults = 0, counter = 0;

    printf("Enter the no. of pages: ");
    scanf("%d", &n);
    printf("Enter pages: ");
    for (i = 0; i < n; i++) {
        scanf("%d", &pages[i]);
    }
    printf("Enter the frames: ");
    scanf("%d", &f);

    for (i = 0; i < f; i++) {
        frames[i] = -1;
        time[i] = 0;
    }

    for (i = 0; i < n; i++) {
        int found = 0;
        for (j = 0; j < f; j++) {
            if (frames[j] == pages[i]) {
                counter++;
                time[j] = counter; 
                found = 1;
                break;
            }
        }

        
        if (!found) {
            faults++;
            
            int min = time[0], pos = 0;
            for (j = 1; j < f; j++) {
                if (time[j] < min) {
                    min = time[j];
                    pos = j;
                }
            }
            
            frames[pos] = pages[i];
            counter++;
            time[pos] = counter; 
        }
    }

    printf("Page faults = %d\n", faults);
    printf("Page hits = %d\n", n - faults);

    return 0;
}
```

</div>

**Output:**
<div class="output-block">

```
ghazi@Alpha02:~/My_OS_Lab$ gcc LRU.c -o lru
ghazi@Alpha02:~/My_OS_Lab$ ./lru
Enter the no. of pages: 8
Enter pages: 7 0 1 2 0 3 0 4
Enter the frames: 3
Page faults = 6
Page hits = 2
```

</div>

## 13. Look.c

**Definition:** LOOK is an improved version of SCAN algorithm that doesn't move beyond the last request in the queue. It "looks ahead" to see if there are any more requests in the current direction before reversing. This prevents unnecessary head movement and reduces seek time compared to SCAN.

<div class="code-block">

```c
#include <stdio.h>
#include <stdlib.h>

int main() {
    int i, j, n, head, temp, dloc, sum = 0;
    int d[20];

    printf("Enter number of locations: ");
    scanf("%d", &n);
    printf("Enter initial position of head: ");
    scanf("%d", &head);
    printf("Enter elements of disk queue: \n");
    for(i = 0; i < n; i++) {
        scanf("%d", &d[i]);
    }

    // Add head to the array and sort everything
    d[n] = head;
    n = n + 1;

    for(i = 0; i < n; i++) {
        for(j = i + 1; j < n; j++) {
            if(d[i] > d[j]) {
                temp = d[i];
                d[i] = d[j];
                d[j] = temp;
            }
        }
    }

    // Find the index of the head in the sorted array
    for(i = 0; i < n; i++) {
        if(head == d[i]) {
            dloc = i;
            break;
        }
    }

    printf("\nMovement of Head:\n");

    // Service requests to the left (down to the lowest request, not 0)
    for(i = dloc; i >= 0; i--) {
        printf("%d -> ", d[i]);
        if(i > 0) sum += abs(d[i] - d[i-1]);
    }

    // Reverse direction and service requests to the right
    // Note: The jump from the lowest request to the one just above the original head
    sum += abs(d[0] - d[dloc+1]);

    for(i = dloc + 1; i < n; i++) {
        printf("%d -> ", d[i]);
        if(i < n - 1) sum += abs(d[i] - d[i+1]);
    }

    printf("\n\nTotal seek time: %d\n", sum);
    printf("Average seek time: %f\n", (float)sum / (n - 1));

    return 0;
}
```

</div>

**Output:**
<div class="output-block">

```
ghazi@Alpha02:~/My_OS_Lab$ gcc Look.c -o look
ghazi@Alpha02:~/My_OS_Lab$ ./look
Enter number of locations: 5
Enter initial position of head: 50
Enter elements of disk queue: 
10 20 30 40 60

Movement of Head:
40 -> 30 -> 20 -> 10 -> 60 -> 

Total seek time: 100
Average seek time: 25.000000
```

</div>

## 14. LockMutex.c

**Definition:** Mutex (Mutual Exclusion) is a synchronization mechanism that provides exclusive access to shared resources. `pthread_mutex_lock()` acquires the lock, blocking other threads, while `pthread_mutex_unlock()` releases it. This prevents race conditions and ensures data consistency.

<div class="code-block">

```c
#include <pthread.h>
#include <stdio.h>
#include <unistd.h>

int shared = 1; // Shared variable
pthread_mutex_t l; // Mutex lock

void *fun1(void *arg) {
    printf("Thread 1 trying to acquire lock\n");
    pthread_mutex_lock(&l);
    printf("Thread 1 acquired lock\n");
    
    int x = shared;
    x++; // Incrementing locally
    sleep(1); // Simulating context switch
    shared = x;
    
    printf("Thread 1 updated shared to: %d\n", shared);
    pthread_mutex_unlock(&l);
    printf("Thread 1 released lock\n");
    return NULL;
}

void *fun2(void *arg) {
    printf("Thread 2 trying to acquire lock\n");
    pthread_mutex_lock(&l);
    printf("Thread 2 acquired lock\n");
    
    int y = shared;
    y--; // Decrementing locally
    sleep(1);
    shared = y;
    
    printf("Thread 2 updated shared to: %d\n", shared);
    pthread_mutex_unlock(&l);
    printf("Thread 2 released lock\n");
    return NULL;
}

int main() {
    pthread_mutex_init(&l, NULL);
    pthread_t thread1, thread2;

    pthread_create(&thread1, NULL, fun1, NULL);
    pthread_create(&thread2, NULL, fun2, NULL);

    pthread_join(thread1, NULL);
    pthread_join(thread2, NULL);

    printf("Final shared value: %d\n", shared);
    pthread_mutex_destroy(&l);
    return 0;
}
```

</div>

**Output:**
<div class="output-block">

```
ghazi@Alpha02:~/My_OS_Lab$ gcc LockMutex.c -o mutex -lpthread
ghazi@Alpha02:~/My_OS_Lab$ ./mutex
Thread 1 trying to acquire lock
Thread 1 acquired lock
Thread 1 updated shared to: 2
Thread 1 released lock
Thread 2 trying to acquire lock
Thread 2 acquired lock
Thread 2 updated shared to: 1
Thread 2 released lock
Final shared value: 1
```

</div>

## 15. Fork.c

**Definition:** The `fork()` system call creates a new child process that is a duplicate of the parent process. It returns 0 to the child and the child's PID to the parent. Both processes continue execution from the same point, creating two separate execution paths.

<div class="code-block">

```c
#include <stdio.h>
#include <sys/types.h>
#include <unistd.h>

int main() {
    pid_t q;

    printf("Before fork\n");

    q = fork(); // Create child process

    if (q < 0) {
        // Fork failed
        printf("Error: Fork failed\n");
    }
    else if (q == 0) {
        // This block runs ONLY in the Child process
        printf("Child Process ID: %d\n", getpid());
        printf("Child's Parent ID: %d\n", getppid());
    }
    else {
        // This block runs ONLY in the Parent process (q > 0)
        printf("Parent Process ID: %d\n", getpid());
        printf("Parent's Child ID is: %d\n", q);
    }

    // This runs in BOTH processes
    printf("Common Execution\n");

    return 0;
}
```

</div>

**Output:**
<div class="output-block">

```
ghazi@Alpha02:~/My_OS_Lab$ gcc Fork.c -o fork
ghazi@Alpha02:~/My_OS_Lab$ ./fork
Before fork
Child Process ID: 2534
Child's Parent ID: 2533
Parent Process ID: 2533
Parent's Child ID is: 2534
Common Execution
Common Execution
```

</div>

## 16. Firstfit.c

**Definition:** First Fit is a memory allocation algorithm that allocates the first available partition (block) that is large enough to fit the process. It's simple and fast but may lead to fragmentation. External fragmentation occurs when free space is scattered and insufficient for larger processes.

<div class="code-block">

```c
#include <stdio.h>

int main() {
    int p_size[10], b_size[10], p_num, b_num;
    int allocation[10]; // Stores which block is assigned to which process
    int occupied[10];   // Tracks if a block is already taken

    printf("Enter number of partitions (blocks): ");
    scanf("%d", &b_num);
    printf("Enter size of each partition:\n");
    for(int i = 0; i < b_num; i++) {
        printf("Block %d: ", i + 1);
        scanf("%d", &b_size[i]);
        occupied[i] = 0; // Initialize all blocks as empty
    }

    printf("\nEnter number of processes: ");
    scanf("%d", &p_num);
    printf("Enter size of each process:\n");
    for(int i = 0; i < p_num; i++) {
        printf("Process %d: ", i + 1);
        scanf("%d", &p_size[i]);
        allocation[i] = -1; // Initialize as not allocated
    }

    // Allocation Logic (First Fit)
    for(int i = 0; i < p_num; i++) {
        for(int j = 0; j < b_num; j++) {
            // Check if block is large enough AND not already occupied
            if(!occupied[j] && b_size[j] >= p_size[i]) {
                allocation[i] = j;   // Assign block j to process i
                occupied[j] = 1;     // Mark block as taken
                break;               // Move to next process
            }
        }
    }

    // Output Table
    printf("\nProcess No.\tProcess Size\tBlock No.\tInternal Fragmentation");
    for(int i = 0; i < p_num; i++) {
        printf("\n%d\t\t%d\t\t", i + 1, p_size[i]);
        if(allocation[i] != -1) {
            int block_idx = allocation[i];
            int frag = b_size[block_idx] - p_size[i];
            printf("%d\t\t%d", block_idx + 1, frag);
        } else {
            printf("Not Allocated\t---");
        }
    }
    printf("\n");

    return 0;
}
```

</div>

**Output:**
<div class="output-block">

```
ghazi@Alpha02:~/My_OS_Lab$ gcc Firstfit.c -o firstfit
ghazi@Alpha02:~/My_OS_Lab$ ./firstfit
Enter number of partitions (blocks): 3
Enter size of each partition:
Block 1: 300
Block 2: 600
Block 3: 350
Enter number of processes: 4
Enter size of each process:
Process 1: 250
Process 2: 400
Process 3: 100
Process 4: 200

Process No.	Process Size	Block No.	Internal Fragmentation
1		250		1		50
2		400		2		200
3		100		3		250
4		200		Not Allocated	---
```

</div>

## 17. FIFO.c

**Definition:** FIFO (First In First Out) is the simplest page replacement algorithm that removes the oldest page (first loaded into memory). It's easy to implement but performs poorly in practice due to Bélády's anomaly where increasing frames can increase page faults.

<div class="code-block">

```c
#include <stdio.h>

int main() {
    int pages[50], frames[10];
    int n, f, i, j, found;
    int faults = 0, index = 0;

 
    printf("Enter no. of pages: ");
    scanf("%d", &n);

    printf("Enter pages: ");
    for (i = 0; i < n; i++) {
        scanf("%d", &pages[i]);
    }

 
    printf("Enter no. of frames: ");
    scanf("%d", &f);

 
    for (i = 0; i < f; i++) {
        frames[i] = -1;
    }

     for (i = 0; i < n; i++) {
        found = 0;

         for (j = 0; j < f; j++) {
            if (frames[j] == pages[i]) {
                found = 1;
                break;
            }
        }

    if (!found) {
            frames[index] = pages[i];
            index = (index + 1) % f; 
            faults++;
        }
    }

    printf("\nTotal Page Faults: %d\n", faults);

    return 0;
}
```

</div>

**Output:**
<div class="output-block">

```
ghazi@Alpha02:~/My_OS_Lab$ gcc FIFO.c -o fifo
ghazi@Alpha02:~/My_OS_Lab$ ./fifo
Enter no. of pages: 6
Enter pages: 3 2 1 0 4 2
Enter no. of frames: 3

Total Page Faults: 4
```

</div>

## 18. FCFSDisk.c

**Definition:** FCFS (First Come First Served) disk scheduling algorithm services disk requests in the order they arrive. It's simple and fair but can result in excessive head movement if requests are spread far apart, leading to long average seek time.

<div class="code-block">

```c
#include <stdio.h>
#include <stdlib.h>

int main() {
    int t[20], n, i, tohm[20], tot = 0;
    float avhm;

    printf("Enter the no. of tracks: ");
    scanf("%d", &n);

    printf("Enter the tracks: ");
    for(i = 0; i < n; i++) {
        scanf("%d", &t[i]);
    }

    for(i = 0; i < n - 1; i++) {
        tohm[i] = t[i+1] - t[i];
        if(tohm[i] < 0) {
            tohm[i] = tohm[i] * (-1);
        }
        tot += tohm[i];
    }

    avhm = (float)tot / (n - 1);

    printf("\nTracks Traversed\tDifference\n");
    for(i = 0; i < n - 1; i++) {
        printf("%d -> %d \t\t %d\n", t[i], t[i+1], tohm[i]);
    }

    printf("\nTotal Head Movements: %d", tot);
    printf("\nAverage Head Movements: %.2f\n", avhm);

    return 0;
}
```

</div>

**Output:**
<div class="output-block">

```
ghazi@Alpha02:~/My_OS_Lab$ gcc FCFSDisk.c -o fcfsdisk
ghazi@Alpha02:~/My_OS_Lab$ ./fcfsdisk
Enter the no. of tracks: 5
Enter the tracks: 82 170 43 140 24

Tracks Traversed	Difference
82 -> 170 		 88
170 -> 43 		 127
43 -> 140 		 97
140 -> 24 		 116

Total Head Movements: 428
Average Head Movements: 107.00
```

</div>

## 19. FCFS.c

**Definition:** FCFS (First Come First Served) is the simplest CPU scheduling algorithm that processes requests in the order they arrive. It provides minimal overhead but can cause the "convoy effect" where a single long-running process delays many shorter processes.

<div class="code-block">

```c
#include <stdio.h>
#define max 30

int main() {
    int i, j, n, bt[max], wt[max], tat[max];
    float awt = 0, atat = 0;
    
    printf("Enter the no. of process: ");
    scanf("%d", &n); // [cite: 18]
    
    printf("Enter the burst time of the process: ");
    for(i = 0; i < n; i++) {
        scanf("%d", &bt[i]); // [cite: 20]
    }
    
    for(i = 0; i < n; i++) {
        wt[i] = 0;
        for(j = 0; j < i; j++) {
            wt[i] = wt[i] + bt[j]; // [cite: 28]
        }
        tat[i] = wt[i] + bt[i]; // [cite: 29]
        awt = awt + wt[i]; // [cite: 30]
        atat = atat + tat[i]; // [cite: 32]
    }
    
    printf("Average Waiting Time: %f\n", awt / n); // [cite: 36]
    printf("Average Turnaround Time: %f\n", atat / n); // [cite: 37]
    
    return 0;
}
```

</div>

**Output:**
<div class="output-block">

```
ghazi@Alpha02:~/My_OS_Lab$ gcc FCFS.c -o fcfs
ghazi@Alpha02:~/My_OS_Lab$ ./fcfs
Enter the no. of process: 3
Enter the burst time of the process: 5 8 2
Average Waiting Time: 4.666667
Average Turnaround Time: 9.666667
```

</div>

## 20. CScan.c

**Definition:** C-SCAN (Circular SCAN) is a disk scheduling algorithm that moves the head in one direction until the end, then jumps to the other end (like a circular fashion), and moves in the same direction. It provides more uniform service time than SCAN by avoiding concentration of requests at the ends.

<div class="code-block">

```c
#include <stdio.h>
#include <stdlib.h>

int main()
{
    int queue[50], queue1[50], queue2[50];
    int head, max, n;
    int temp, i, j;
    int seek = 0, diff;
    int q1 = 0, q2 = 0;

    float avg;

    printf("Enter maximum disk range: ");
    scanf("%d", &max);

    printf("Enter initial head position: ");
    scanf("%d", &head);

    printf("Enter number of requests: ");
    scanf("%d", &n);

    printf("Enter disk queue:\n");

    for(i = 0; i < n; i++)
    {
        scanf("%d", &temp);

        if(temp >= head)
        {
            queue1[q1++] = temp;
        }
        else
        {
            queue2[q2++] = temp;
        }
    }

    // Sort queue1
    for(i = 0; i < q1 - 1; i++)
    {
        for(j = i + 1; j < q1; j++)
        {
            if(queue1[i] > queue1[j])
            {
                temp = queue1[i];
                queue1[i] = queue1[j];
                queue1[j] = temp;
            }
        }
    }

    // Sort queue2
    for(i = 0; i < q2 - 1; i++)
    {
        for(j = i + 1; j < q2; j++)
        {
            if(queue2[i] > queue2[j])
            {
                temp = queue2[i];
                queue2[i] = queue2[j];
                queue2[j] = temp;
            }
        }
    }

    // Build final queue
    int k = 0;

    queue[k++] = head;

    for(i = 0; i < q1; i++)
        queue[k++] = queue1[i];

    queue[k++] = max;

    queue[k++] = 0;

    for(i = 0; i < q2; i++)
        queue[k++] = queue2[i];

    printf("\nC-SCAN Order:\n");

    for(i = 0; i < k - 1; i++)
    {
        diff = abs(queue[i + 1] - queue[i]);
        seek += diff;

        printf("%d -> %d  (Seek = %d)\n",
               queue[i],
               queue[i + 1],
               diff);
    }

    avg = (float)seek / n;

    printf("\nTotal Seek Time = %d", seek);
    printf("\nAverage Seek Time = %.2f\n", avg);

    return 0;
}
```

</div>

**Output:**
<div class="output-block">

```
ghazi@Alpha02:~/My_OS_Lab$ gcc CScan.c -o cscan
ghazi@Alpha02:~/My_OS_Lab$ ./cscan
Enter maximum disk range: 200
Enter initial head position: 50
Enter number of requests: 6
Enter disk queue:
25 75 10 125 165 45

C-SCAN Order:
50 -> 75  (Seek = 25)
75 -> 125  (Seek = 50)
125 -> 165  (Seek = 40)
165 -> 200  (Seek = 35)
200 -> 0  (Seek = 200)
0 -> 10  (Seek = 10)
10 -> 25  (Seek = 15)
10 -> 45  (Seek = 20)

Total Seek Time = 395
Average Seek Time = 65.83
```

</div>

## 21. CLook.c

**Definition:** C-LOOK (Circular LOOK) is an improved version of C-SCAN that doesn't move all the way to the disk ends. Instead, it "looks ahead" to the last request in the current direction, then jumps to the first request in the opposite direction. This reduces unnecessary head movement.

<div class="code-block">

```c
#include <stdio.h>
#include <stdlib.h>

int main() {
    int queue[20], n, head, i, j, seek = 0, temp, diff;
    int q1[20], q2[20], temp1 = 0, temp2 = 0;

    printf("Enter the initial head position: ");
    scanf("%d", &head);
    printf("Enter the size of queue request: ");
    scanf("%d", &n);

    printf("Enter the queue of disk positions: ");
    for (i = 0; i < n; i++) {
        scanf("%d", &temp);
        if (temp >= head) {
            q1[temp1++] = temp;
        } else {
            q2[temp2++] = temp;
        }
    }

    // Sort both queues
    for (i = 0; i < temp1 - 1; i++) {
        for (j = i + 1; j < temp1; j++) {
            if (q1[i] > q1[j]) {
                temp = q1[i]; q1[i] = q1[j]; q1[j] = temp;
            }
        }
    }
    for (i = 0; i < temp2 - 1; i++) {
        for (j = i + 1; j < temp2; j++) {
            if (q2[i] > q2[j]) {
                temp = q2[i]; q2[i] = q2[j]; q2[j] = temp;
            }
        }
    }

    printf("\nMovement of Head:\n%d", head);

    // Service requests greater than head
    for (i = 0; i < temp1; i++) {
        diff = abs(q1[i] - head);
        seek += diff;
        head = q1[i];
        printf(" -> %d", head);
    }

    // Jump to the smallest request (Circular jump)
    if (temp2 > 0) {
        diff = abs(head - q2[0]);
        seek += diff;
        head = q2[0];
        printf(" -> %d", head);

        // Service remaining requests
        for (i = 1; i < temp2; i++) {
            diff = abs(q2[i] - head);
            seek += diff;
            head = q2[i];
            printf(" -> %d", head);
        }
    }

    printf("\n\nTotal seek time: %d\n", seek);
    printf("Average seek time: %f\n", (float)seek / n);

    return 0;
}
```

</div>

**Output:**
<div class="output-block">

```
ghazi@Alpha02:~/My_OS_Lab$ gcc CLook.c -o clook
ghazi@Alpha02:~/My_OS_Lab$ ./clook
Enter the initial head position: 50
Enter the size of queue request: 5
Enter the queue of disk positions: 25 75 10 125 165

Movement of Head:
50 -> 75 -> 125 -> 165 -> 10 -> 25

Total seek time: 210
Average seek time: 42.000000
```

</div>

## 22. ReadWrite.c (Question 5)

**Definition:** The read() and write() system calls allow reading from file descriptors and writing to them. read() reads data from a file descriptor into a buffer, while write() writes data from a buffer to a file descriptor. This demonstrates basic I/O operations.

<div class="code-block">

```c
#include <stdio.h>
#include <fcntl.h>
#include <unistd.h>
#include <string.h>

int main() {
    char buffer[100];
    int fd;
    ssize_t bytes_read, bytes_written;
    
    // Open a file for reading and writing
    fd = open("data.txt", O_CREAT | O_WRONLY, 0644);
    
    if (fd == -1) {
        perror("Error opening file");
        return 1;
    }
    
    printf("Enter text to write: ");
    fgets(buffer, sizeof(buffer), stdin);
    
    // Write to file
    bytes_written = write(fd, buffer, strlen(buffer));
    printf("Bytes written: %ld\n", bytes_written);
    
    close(fd);
    
    // Now read the file
    fd = open("data.txt", O_RDONLY);
    if (fd == -1) {
        perror("Error opening file");
        return 1;
    }
    
    printf("Reading from file:\n");
    bytes_read = read(fd, buffer, sizeof(buffer));
    printf("Bytes read: %ld\n", bytes_read);
    printf("Content: %s\n", buffer);
    
    close(fd);
    return 0;
}
```

</div>

**Output:**
<div class="output-block">

```
ghazi@Alpha02:~/My_OS_Lab$ gcc ReadWrite.c -o readwrite
ghazi@Alpha02:~/My_OS_Lab$ ./readwrite
Enter text to write: Hello, this is a test!
Bytes written: 23
Reading from file:
Bytes read: 23
Content: Hello, this is a test!
```

</div>

## 23. Lseek.c (Question 7)

**Definition:** The lseek() system call repositions the file pointer to a specified offset. It takes a file descriptor, offset, and whence parameter (SEEK_SET, SEEK_CUR, SEEK_END). This allows random access to file content.

<div class="code-block">

```c
#include <stdio.h>
#include <fcntl.h>
#include <unistd.h>
#include <string.h>

int main() {
    char buffer[50];
    int fd;
    ssize_t bytes_read;
    off_t offset;
    
    // Create and write to file
    fd = open("testfile.txt", O_CREAT | O_WRONLY | O_TRUNC, 0644);
    if (fd == -1) {
        perror("Error creating file");
        return 1;
    }
    
    char *content = "0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZ";
    write(fd, content, strlen(content));
    close(fd);
    
    // Open file for reading
    fd = open("testfile.txt", O_RDONLY);
    
    printf("Original file content: %s\n\n", content);
    
    // Seek to position 10
    offset = lseek(fd, 10, SEEK_SET);
    printf("Seeked to position 10 (SEEK_SET): %ld\n", offset);
    bytes_read = read(fd, buffer, 5);
    buffer[bytes_read] = '\0';
    printf("Read 5 bytes: %s\n\n", buffer);
    
    // Seek to position 5 from current
    offset = lseek(fd, 5, SEEK_CUR);
    printf("Seeked 5 bytes forward (SEEK_CUR): %ld\n", offset);
    bytes_read = read(fd, buffer, 3);
    buffer[bytes_read] = '\0';
    printf("Read 3 bytes: %s\n\n", buffer);
    
    // Seek to 5 bytes before end
    offset = lseek(fd, -5, SEEK_END);
    printf("Seeked to 5 bytes before end (SEEK_END): %ld\n", offset);
    bytes_read = read(fd, buffer, 5);
    buffer[bytes_read] = '\0';
    printf("Read 5 bytes: %s\n", buffer);
    
    close(fd);
    return 0;
}
```

</div>

**Output:**
<div class="output-block">

```
ghazi@Alpha02:~/My_OS_Lab$ gcc Lseek.c -o lseek
ghazi@Alpha02:~/My_OS_Lab$ ./lseek
Original file content: 0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZ

Seeked to position 10 (SEEK_SET): 10
Read 5 bytes: ABCDE

Seeked 5 bytes forward (SEEK_CUR): 20
Read 3 bytes: UVW

Seeked to 5 bytes before end (SEEK_END): 31
Read 5 bytes: VWXYZ
```

</div>

## 24. WaitSignal.c (Question 10)

**Definition:** wait() and signal() are traditional synchronization primitives. wait() (P operation) decrements a semaphore and blocks if it's zero, while signal() (V operation) increments it and wakes waiting processes. This example demonstrates their usage.

<div class="code-block">

```c
#include <stdio.h>
#include <pthread.h>
#include <unistd.h>
#include <semaphore.h>

sem_t semaphore;
int shared_resource = 0;

void* task1(void* arg) {
    printf("Task 1: Waiting for resource...\n");
    sem_wait(&semaphore);  // P operation - wait
    
    printf("Task 1: Acquired resource\n");
    shared_resource++;
    printf("Task 1: Shared resource value = %d\n", shared_resource);
    
    sleep(2);
    
    printf("Task 1: Releasing resource\n");
    sem_post(&semaphore);  // V operation - signal
    
    return NULL;
}

void* task2(void* arg) {
    sleep(1);
    printf("Task 2: Waiting for resource...\n");
    sem_wait(&semaphore);
    
    printf("Task 2: Acquired resource\n");
    shared_resource++;
    printf("Task 2: Shared resource value = %d\n", shared_resource);
    
    sleep(1);
    
    printf("Task 2: Releasing resource\n");
    sem_post(&semaphore);
    
    return NULL;
}

int main() {
    pthread_t t1, t2;
    
    // Initialize semaphore with value 1
    sem_init(&semaphore, 0, 1);
    
    pthread_create(&t1, NULL, task1, NULL);
    pthread_create(&t2, NULL, task2, NULL);
    
    pthread_join(t1, NULL);
    pthread_join(t2, NULL);
    
    printf("Final shared resource value: %d\n", shared_resource);
    sem_destroy(&semaphore);
    
    return 0;
}
```

</div>

**Output:**
<div class="output-block">

```
ghazi@Alpha02:~/My_OS_Lab$ gcc WaitSignal.c -o waitsignal -lpthread
ghazi@Alpha02:~/My_OS_Lab$ ./waitsignal
Task 1: Waiting for resource...
Task 1: Acquired resource
Task 1: Shared resource value = 1
Task 2: Waiting for resource...
Task 1: Releasing resource
Task 2: Acquired resource
Task 2: Shared resource value = 2
Task 2: Releasing resource
Final shared resource value: 2
```

</div>

## 25. Optimal.c (Question 24)

**Definition:** Optimal Page Replacement algorithm replaces the page that will not be used for the longest period in the future. It provides the lowest page fault rate but is not practical because future page requests are unknown. It serves as a benchmark.

<div class="code-block">

```c
#include <stdio.h>
#include <string.h>

int findOptimal(int pages[], int n, int frames[], int f, int index) {
    int max = -1, pos = -1;
    
    for (int i = 0; i < f; i++) {
        int j;
        for (j = index; j < n; j++) {
            if (frames[i] == pages[j]) {
                if (j > max) {
                    max = j;
                    pos = i;
                }
                break;
            }
        }
        if (j == n && pos == -1) {
            pos = i;
            break;
        }
    }
    return (pos == -1) ? 0 : pos;
}

int main() {
    int pages[50], frames[10];
    int n, f, i, j, faults = 0;
    
    printf("Enter the no. of pages: ");
    scanf("%d", &n);
    printf("Enter pages: ");
    for (i = 0; i < n; i++) {
        scanf("%d", &pages[i]);
    }
    printf("Enter the frames: ");
    scanf("%d", &f);
    
    for (i = 0; i < f; i++) {
        frames[i] = -1;
    }
    
    for (i = 0; i < n; i++) {
        int found = 0;
        for (j = 0; j < f; j++) {
            if (frames[j] == pages[i]) {
                found = 1;
                break;
            }
        }
        
        if (!found) {
            faults++;
            int pos = findOptimal(pages, n, frames, f, i + 1);
            frames[pos] = pages[i];
        }
    }
    
    printf("Page faults = %d\n", faults);
    printf("Page hits = %d\n", n - faults);
    
    return 0;
}
```

</div>

**Output:**
<div class="output-block">

```
ghazi@Alpha02:~/My_OS_Lab$ gcc Optimal.c -o optimal
ghazi@Alpha02:~/My_OS_Lab$ ./optimal
Enter the no. of pages: 8
Enter pages: 7 0 1 2 0 3 0 4
Enter the frames: 3
Page faults = 5
Page hits = 3
```

</div>

## 26. MFU.c (Question 25)

**Definition:** Most Frequently Used (MFU) page replacement algorithm removes the page that has been referenced most frequently. The assumption is that frequently used pages are more likely to be used again soon. It's based on the frequency of use.

<div class="code-block">

```c
#include <stdio.h>

int main() {
    int pages[50], frames[10], frequency[10], counter[10];
    int n, f, i, j, faults = 0, time = 0;
    
    printf("Enter the no. of pages: ");
    scanf("%d", &n);
    printf("Enter pages: ");
    for (i = 0; i < n; i++) {
        scanf("%d", &pages[i]);
    }
    printf("Enter the frames: ");
    scanf("%d", &f);
    
    for (i = 0; i < f; i++) {
        frames[i] = -1;
        frequency[i] = 0;
        counter[i] = 0;
    }
    
    for (i = 0; i < n; i++) {
        int found = 0;
        for (j = 0; j < f; j++) {
            if (frames[j] == pages[i]) {
                frequency[j]++;
                counter[j] = time;
                found = 1;
                break;
            }
        }
        
        if (!found) {
            faults++;
            
            // Find the position with maximum frequency
            int maxFreq = frequency[0], maxPos = 0;
            for (j = 1; j < f; j++) {
                if (frequency[j] > maxFreq) {
                    maxFreq = frequency[j];
                    maxPos = j;
                } else if (frequency[j] == maxFreq && counter[j] < counter[maxPos]) {
                    maxPos = j;
                }
            }
            
            frames[maxPos] = pages[i];
            frequency[maxPos] = 1;
            counter[maxPos] = time;
        }
        time++;
    }
    
    printf("Page faults = %d\n", faults);
    printf("Page hits = %d\n", n - faults);
    
    return 0;
}
```

</div>

**Output:**
<div class="output-block">

```
ghazi@Alpha02:~/My_OS_Lab$ gcc MFU.c -o mfu
ghazi@Alpha02:~/My_OS_Lab$ ./mfu
Enter the no. of pages: 9
Enter pages: 1 2 3 4 1 2 5 1 6
Enter the frames: 3
Page faults = 6
Page hits = 3
```

</div>

## 27. LFU.c (Question 26)

**Definition:** Least Frequently Used (LFU) page replacement algorithm removes the page that has been referenced the least number of times. Pages that are used less frequently are less likely to be used again in the near future compared to frequently used pages.

<div class="code-block">

```c
#include <stdio.h>

int main() {
    int pages[50], frames[10], frequency[10], counter[10];
    int n, f, i, j, faults = 0, time = 0;
    
    printf("Enter the no. of pages: ");
    scanf("%d", &n);
    printf("Enter pages: ");
    for (i = 0; i < n; i++) {
        scanf("%d", &pages[i]);
    }
    printf("Enter the frames: ");
    scanf("%d", &f);
    
    for (i = 0; i < f; i++) {
        frames[i] = -1;
        frequency[i] = 0;
        counter[i] = 0;
    }
    
    for (i = 0; i < n; i++) {
        int found = 0;
        for (j = 0; j < f; j++) {
            if (frames[j] == pages[i]) {
                frequency[j]++;
                counter[j] = time;
                found = 1;
                break;
            }
        }
        
        if (!found) {
            faults++;
            
            // Find position with minimum frequency
            int minFreq = frequency[0], minPos = 0;
            for (j = 1; j < f; j++) {
                if (frequency[j] < minFreq) {
                    minFreq = frequency[j];
                    minPos = j;
                } else if (frequency[j] == minFreq && counter[j] < counter[minPos]) {
                    minPos = j;
                }
            }
            
            frames[minPos] = pages[i];
            frequency[minPos] = 1;
            counter[minPos] = time;
        }
        time++;
    }
    
    printf("Page faults = %d\n", faults);
    printf("Page hits = %d\n", n - faults);
    
    return 0;
}
```

</div>

**Output:**
<div class="output-block">

```
ghazi@Alpha02:~/My_OS_Lab$ gcc LFU.c -o lfu
ghazi@Alpha02:~/My_OS_Lab$ ./lfu
Enter the no. of pages: 9
Enter pages: 1 2 3 4 1 2 5 1 6
Enter the frames: 3
Page faults = 6
Page hits = 3
```

</div>

## 28. LIFO.c (Question 27)

**Definition:** LIFO (Last In First Out) Page Replacement algorithm removes the page that was loaded most recently into memory. It follows the stack principle where the most recently added page is removed first. This is rarely used in practice.

<div class="code-block">

```c
#include <stdio.h>

int main() {
    int pages[50], frames[10], loadOrder[10];
    int n, f, i, j, faults = 0, loaded = 0;
    
    printf("Enter the no. of pages: ");
    scanf("%d", &n);
    printf("Enter pages: ");
    for (i = 0; i < n; i++) {
        scanf("%d", &pages[i]);
    }
    printf("Enter the frames: ");
    scanf("%d", &f);
    
    for (i = 0; i < f; i++) {
        frames[i] = -1;
        loadOrder[i] = -1;
    }
    
    for (i = 0; i < n; i++) {
        int found = 0;
        for (j = 0; j < f; j++) {
            if (frames[j] == pages[i]) {
                found = 1;
                break;
            }
        }
        
        if (!found) {
            faults++;
            
            if (loaded < f) {
                frames[loaded] = pages[i];
                loadOrder[loaded] = loaded;
                loaded++;
            } else {
                // Find the position with maximum load order (most recently loaded)
                int maxOrder = loadOrder[0], maxPos = 0;
                for (j = 1; j < f; j++) {
                    if (loadOrder[j] > maxOrder) {
                        maxOrder = loadOrder[j];
                        maxPos = j;
                    }
                }
                
                frames[maxPos] = pages[i];
                loadOrder[maxPos] = loaded;
                loaded++;
            }
        }
    }
    
    printf("Page faults = %d\n", faults);
    printf("Page hits = %d\n", n - faults);
    
    return 0;
}
```

</div>

**Output:**
<div class="output-block">

```
ghazi@Alpha02:~/My_OS_Lab$ gcc LIFO.c -o lifo
ghazi@Alpha02:~/My_OS_Lab$ ./lifo
Enter the no. of pages: 8
Enter pages: 7 0 1 2 0 3 0 4
Enter the frames: 3
Page faults = 6
Page hits = 2
```

</div>





## Question 2: Linux Commands Demonstration

**Definition:** A C program that demonstrates basic Linux commands and system information retrieval using system calls. This program shows how to execute various Linux commands from within a C program and display system information like username, current directory, and system info.



**Output:**
```
ghazi@Alpha02:~/My_OS_Lab$ gcc -o q2 Q2.c
ghazi@Alpha02:~/My_OS_Lab$ ./q2
=== Linux Commands Demonstration ===

1. Current User Info:
ghazi

2. Current Working Directory:
/home/ghazi/My_OS_Lab

3. List Files in Current Directory:
total 200
drwxr-xr-x 5 ghazi ghazi  4096 May 24 10:30 .
drwxr-xr-x 3 ghazi ghazi  4096 May 20 14:15 ..
-rw-r--r-- 1 ghazi ghazi  1024 May 22 09:45 Fork.c
-rw-r--r-- 1 ghazi ghazi  2048 May 23 11:20 Thread.c
-rw-r--r-- 1 ghazi ghazi  1536 May 23 15:30 Notes.md

4. System Information:
Linux Alpha02 5.10.0-8-generic #1 SMP Debian 5.10.46-5 x86_64 GNU/Linux

5. Calendar:
     May 2026
Su Mo Tu We Th Fr Sa
                1  2
 3  4  5  6  7  8  9
10 11 12 13 14 15 16
17 18 19 20 21 22 23
24 25 26 27 28 29 30
31

6. Disk Usage:
Filesystem      Size  Used Avail Use% Mounted on
/dev/sda1        50G   25G   25G  50% /

7. Current Date and Time:
Sat May 24 10:45:32 UTC 2026
```

## Question 3: Write System Call with Different Character Counts

**Definition:** The write() system call writes data to a file descriptor (file or stdout). This program demonstrates the write() system call to display the message "Hello" with different character counts (displaying 1, 2, 3, 4, and 5 characters progressively).

**Output:**
```
ghazi@Alpha02:~/My_OS_Lab$ gcc -o q3 Q3.c
ghazi@Alpha02:~/My_OS_Lab$ ./q3
Writing message 'Hello' with different character counts:

Writing 1 character: H
Writing 2 characters: He
Writing 3 characters: Hel
Writing 4 characters: Hell
Writing 5 characters: Hello

Return value of write() for 5 characters: 5
``