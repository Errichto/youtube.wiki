### Notes and suggestions for [Competitive Programmer's Handbook](https://cses.fi/book/book.pdf).

## Greedy algorithms
* Say that if coins are divisors of each other then the greedy always works correctly.
* Deadlines problem is very confusing. It's intuitive that you get 0 points if you don't finish before a deadline. Those artificial deadlines just increase the score by $d_i$ for each task. If we need to choose a subset of tasks and finish each of them before its deadline, then we should still sort by duration and then do dp[i][time] - best possible score so far.
* Is "minimizing sums" greedy?

## Dynamic programming
* Say that INF is something like 1e9+5 because for INF=INT_MAX it overflows when we increase it by 1 here: best = min(best, solve(x-c)+1);
* sadfas