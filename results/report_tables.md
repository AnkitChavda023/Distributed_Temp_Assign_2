# Q2 - Column-Row Matrix Multiplication: Results

Input sizes: Small = 500x500 times 500x500; Medium = 1000x1000 times 1000x1000; Large = 2000x2000 times 2000x2000; Very large = 4000x4000 times 4000x4000.
Timings are the fastest of the repeated runs, in seconds.

## Speed-up $S(P) = T_1 / T_P$

| Input size | $P=1$ | $P=2$ | $P=4$ | $P=8$ |
|------------|:-----:|:-----:|:-----:|:-----:|
| Small | 1.00 | 1.87 | 3.06 | 4.85 |
| Medium | 1.00 | 1.96 | 3.63 | 6.47 |
| Large | 1.00 | 2.00 | 3.87 | 7.34 |
| Very large | 1.00 | 1.99 | 3.94 | 7.68 |

## Runtime (seconds)

| Input size | $P=1$ | $P=2$ | $P=4$ | $P=8$ |
|------------|:-----:|:-----:|:-----:|:-----:|
| Small | 0.0672 | 0.0358 | 0.0220 | 0.0138 |
| Medium | 0.5284 | 0.2699 | 0.1455 | 0.0816 |
| Large | 4.2490 | 2.1292 | 1.0973 | 0.5789 |
| Very large | 34.0989 | 17.1120 | 8.6465 | 4.4398 |

## Efficiency $E(P) = S(P)/P$

| Input size | $P=1$ | $P=2$ | $P=4$ | $P=8$ |
|------------|:-----:|:-----:|:-----:|:-----:|
| Small | 1.00 | 0.94 | 0.76 | 0.61 |
| Medium | 1.00 | 0.98 | 0.91 | 0.81 |
| Large | 1.00 | 1.00 | 0.97 | 0.92 |
| Very large | 1.00 | 1.00 | 0.99 | 0.96 |

## Communication vs. computation

Percentage of each run spent inside MPI calls (scattering the column-row pairs, plus the final reduce).

| Input size | $P=1$ | $P=2$ | $P=4$ | $P=8$ |
|------------|:-----:|:-----:|:-----:|:-----:|
| Small | 1.4% | 6.4% | 22.0% | 35.1% |
| Medium | 0.6% | 2.2% | 8.6% | 16.3% |
| Large | 0.3% | 0.9% | 3.9% | 8.1% |
| Very large | 0.2% | 0.4% | 1.8% | 4.0% |

