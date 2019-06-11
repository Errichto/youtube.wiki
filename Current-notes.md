* **Edit the pinned comment on Facebook/Errichto.**

### Dynamic programming lecture - how to approach a problem?

### DP 1

* Say that this lecture we'll solve Fibonacci, stairs and min-path in a grid. Then harder problems in next lectures. Each lecture is some theory and some problems.
* Typically, all the problems that require to maximize or minimize certain quantity or counting problems that say to count the arrangements under certain condition or certain probability problems can be solved by using Dynamic Programming.
  * In short, those are optimization or combinatorial problems. Sometimes it's "count the number of ways/paths" or just "check if getting exactly that value is possible".
* Wikipedia says: "The word dynamic was chosen by Bellman to capture the time-varying aspect of the problems, and because it sounded impressive."
* Why iterative over recursion? (https://www.quora.com/Are-there-any-good-resources-or-tutorials-for-dynamic-programming-DP-besides-the-TopCoder-tutorial/answer/Michal-Danil%C3%A1k?share=1&srid=3OBi)
  * iteration is much faster than recursion
  * one can easily see time and space complexity of the algorithm
  * source code is short and clean
  * It allows some more complicated techniques in harder problems, like prefix sums and segment trees.
* Sometimes recursion is better
  * Visiting too many states. Given N, you can repeatedly divide it by 2 or 3. Count something? Recursion will get to some states only.
  * When it's hard to figure out the order, e.g. in graphs. For DAG's, you can do topo-sort first.
* First maybe try greedy?
  * Some problems are a mix of two. The example is max-subarray sum (Kadane's algorithm).
* Fibonacci (https://leetcode.com/problems/fibonacci-number/)
  * Make a drawing (tree).
  * Mention factorial.
* Stairs: count ways to get from step 1 to N, if you can jump to one of next 2/3 steps (https://leetcode.com/problems/climbing-stairs/).
  * What if we can make at most K jumps? K is given, K <= N.
* Min path from top-left to bottom-right corner in a grid
  * link: https://leetcode.com/problems/minimum-path-sum/
  * counting version: https://leetcode.com/problems/unique-paths/

### DP 2

* Given some numbers like {1, 3, 5} or {1, 2, 3}, we need to tell the total number of ways we can form a number 'N' using the sum of the given three numbers, allowing repetitions and different arrangements. https://leetcode.com/problems/combination-sum-iv/
* Coin change
  * the minimum number of coins used (https://leetcode.com/problems/coin-change/)
  * the number of ways (https://leetcode.com/problems/coin-change-2/)
* Forward vs. pull-from-previous dp (TODO: what's the proper name?)

### DP 3

* A line of N wines, i-th with price p[i]. You can sell leftmost or rightmost. The j-th sell gives j*p[i] money. Find the optimal order.
  * We can either define dp[L][R] as the best score so far or the best score for the remaining interval [L, R].
  * Think what is important after making some decisions.
  * https://www.quora.com/How-do-I-figure-out-how-to-iterate-over-the-parameters-and-write-bottom-up-solutions-to-dynamic-programming-related-problems
  * https://www.quora.com/Are-there-any-good-resources-or-tutorials-for-dynamic-programming-DP-besides-the-TopCoder-tutorial/answer/Michal-Danil%C3%A1k?share=1&srid=3OBi
* Knapsack
  * A state can be defined as the set of parameters that can uniquely identify a certain position or standing in the given problem. This set of parameters should be as small as possible to reduce state space.
For example: In our famous Knapsack problem, we define our state by two parameters index and weight i.e DP[index][weight]. Here DP[index][weight] tells us the maximum profit it can make by taking items from range 0 to index having the capacity of sack to be weight. Therefore, here the parameters index and weight together can uniquely identify a subproblem for the knapsack problem. https://atcoder.jp/contests/dp/tasks/dp_d There will be a nice twist in the next lecture/video, where weights can be huge but values are small.
* Why shortest path (in a graph with positive edges) works and the longest path doesn't. We would have to keep track of all visited vertices so far.

### DP 4 (problems)

* Hmm, maybe this should be split into separate videos?
* First six problems from atcoder dp contest.
* bonus problem: https://codeforces.com/problemset/problem/166/E

### Garsia–Wachs algorithm
* https://atcoder.jp/contests/dp/tasks/dp_n
* https://atcoder.jp/contests/dp/submissions/3948843
* https://www.lydsy.com/JudgeOnline/problem.php?id=3229

### Pros and cons of moving problem-solving streams to the secondary channel.

Pros of moving
* Keep the first channel clean, mainly with 10-minute videos.
* It's easier to stream to one place all the time.

Cons
* It's still solving problems, just in a slightly different format.
* More content -> more views and subscribers.

### How do I see my channel in a year?