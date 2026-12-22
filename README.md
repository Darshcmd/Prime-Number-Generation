# Prime-Number-Generation
This is a C program that generates all prime numbers up to any number you want. You can choose one of three methods: the naive way, the Sieve of Eratosthenes, or the Linear Sieve. The naive method is simple, it checks every number for divisibility but is slow for big numbers. The Sieve of Eratosthenes is faster, marking multiples of primes and skipping them, while using more memory. The Linear Sieve is the fastest, marking each number only once efficiently.

![The numbers 1 to 100 under two sieves. Eratosthenes makes 104 marks on the 74 composites, so 30 is marked three times, by 2, 3 and 5. The linear sieve makes 74 marks, one per composite. Both leave the same 25 primes unmarked.](docs/images/sieve-marks.png)

*Every mark `code.c` makes for n = 100, recorded from the running program. The linear sieve marks each composite once, by its smallest prime factor.*

![Work drawn to scale for n = 100: 5,049 remainder tests for the naive method, 104 marks for Eratosthenes, 74 for the linear sieve, and 25 primes found. A table extends the counts to n = 100,000, where they are 5,000,049,999, 193,078 and 90,407.](docs/images/operation-counts.png)

*Area is the number of times the innermost operation runs, counted by adding counters to `code.c`. These are counts, not times: the linear sieve also does one remainder test per mark, so fewer marks does not by itself mean a shorter run.*

This program is part of the research I am working on, exploring patterns in prime numbers and how different algorithms work. You can run it, pick a method, enter the number up to which you want primes, and it will print all the primes. This project helped me understand different approaches, compare their speeds, and practice arrays, loops, and dynamic memory in C. It’s a small but meaningful step in combining math and programming for research exploration for the project that I'm working on.
