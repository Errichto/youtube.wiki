# Existing resources
* https://en.wikipedia.org/wiki/Gaussian_elimination (example explained)
* https://cp-algorithms.com/linear_algebra/linear-system-gauss.html (programming, precision, modulo 2 version)
* https://codeforces.com/blog/entry/68953 (detailed explanation on algebra behind bitwise Gaussian Elimination)

# Introduction
* Real values, N, a[i] <= 5, exactly one solution, error 1e-4, print the one solution
* N <= 100 modulo P, say 0 or 1 or many solutions

# Binary
* number of XORS of subsets, N <= 5e5, a[i] <= 1e18
* XOR maximization https://www.spoj.com/problems/XMAX/
* Zero XOR Subset https://codeforces.com/contest/1101/problem/G
* You are given a sequence of integers (N <= 10^5, a[i] <= 10^9) and there are two players.
First Alice removes some numbers and then Bob removes some of the remaining numbers but can't remove everything.
Then they play a NIM game, Alice starts.
How many numbers at least should Alice remove in order to ensure the victory in NIM game later?
This is a very simplified problem Magic Matches Game https://community.topcoder.com/stat?c=problem_statement&pm=11676 .
* Same problem but every number has a price of removing b[i].
This time Alice pays for removing numbers and needs to minimize the total cost.

# Extra
* Ivan and Burgers https://codeforces.com/contest/1100/problem/F
* SumOfXor (non-trivial!) https://community.topcoder.com/stat?c=problem_statement&pm=14348
* Process Q <= 100,000 updates of two types: insert and remove element x (x <= 10^6). Print basis size after every update.

<details><summary>complexity</summary>O(Q*log^3) with a segment tree</details>

# Random Walk
* You are given a small directed graph (N, M <= 50). We start at vertex 1. In every move we use a random edge going out of the current vertex. Find the expected value of number of moves before we get to vertex N. (These constraints are already dangerous for precision.)
  * Say something like: _You can safely assume that the average number of spaces visited by a ball before hitting a target will not exceed 10^9. It would not make for a very enjoyable game if the ball just bounces forever!_ (this is from ICPC hard problem, not really enough)
  * bonus, Snakes and Ladders https://uva.onlinejudge.org/index.php?option=com_onlinejudge&Itemid=8&page=show_problem&problem=4775
  * If the graph has special structure, we can do this faster. Examples: moving forward by 1 or getting back; or the Japanese (?) problem
* KMP https://acm.timus.ru/problem.aspx?space=1&num=1677
* https://open.kattis.com/problems/lostinthewoods
* https://www.hackerrank.com/challenges/frog-in-maze/problem (probability instead of EV)
* https://codeforces.com/problemset/problem/1265/E
* https://csacademy.com/contest/round-52/task/an-unstable-graph/statement/ and this is another reason why organizers shouldn't require real values (modulo would prevent my stupid solution BUT maybe the answer wouldn't exist?)
* https://codeforces.com/problemset/problem/1265/E & https://codeforces.com/contest/1264/problem/C

# Maybe

* quite easy: stupid sequence, powers of x, https://onlinejudge.org/external/113/11319.pdf
* hard problem suggested by SnapDragon https://judge.icpc.global/problems/pachinko
* todo, check-out this list of problems: https://a2oj.pratikdaigavane.me/category59
* translate to English https://www.overleaf.com/project/5c7692c919fec4365291d45d