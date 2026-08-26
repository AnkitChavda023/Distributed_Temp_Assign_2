# Q2 - Distributed Matrix Multiplication (Column-Row Method)

This program computes C = A x B for a matrix A (m x n) and a matrix B (n x p),
using the column-row method. Instead of the usual row-by-column
multiplication, we break the problem into n rank-1 outer products and add
them all up:

```
C = sum over k = 1..n of  A[:,k] times B[k,:]
```

So column k of A is paired with row k of B to make one outer product, and C
is just the sum of all n of these. The n pairs are split across the
processes. Each process multiplies and adds up only the pairs it was given,
producing one local m x p matrix, and then all the local matrices are added
together using MPI_Reduce with MPI_SUM.

This is different from the Row-Row method in one important way: here nothing
is broadcast in full, and the final collection step is a sum, not a gather.

## Folder layout

```
src/matmul_mpi.cpp    the MPI implementation (this is the actual deliverable)
src/matmul_seq.cpp    plain sequential version, used for correctness checks and single-core timing
src/gen_matrix.cpp    generates test matrices, same seed always gives the same file
scripts/build.sh              compiles everything into bin/
scripts/run_correctness.sh    runs correctness checks for P = 1, 2, 4, 8
scripts/run_benchmark.sh      runs the timing sweep and writes results/
scripts/summarize.py          turns the raw benchmark CSV into report tables
scripts/job_q2.slurm          SLURM job that builds, verifies and benchmarks in one go
data/                 example inputs from the question paper, plus edge cases
results/              everything the scripts generate: timings, tables, logs
```

## Input and output format

Input file looks like this:

```
m n p
<m lines of n integers>     A
<n lines of p integers>     B
```

The program prints m lines of p integers, which is matrix C, and nothing
else, so the output can be diffed directly against an expected file. Timing
numbers only show up on stderr, and only if you pass --time.

Here is the worked example from the question paper (data/example1.txt):

```
3 2 3          A = [ 1  2]      B = [2  3  4]
1 2                [ 0  3]          [1  0 -1]
0 3                [-1  4]
-1 4
2 3 4          C = [4  3  2]
1 0 -1             [3  0 -3]
                   [2 -3 -8]
```

## How to build

```bash
module load hpcx-2.7.0/hpcx-ompi     # only needed on the cluster
bash scripts/build.sh
```

This just runs:

```bash
mpicxx -O2 -std=c++17 -o bin/matmul_mpi src/matmul_mpi.cpp
g++    -O2 -std=c++17 -o bin/matmul_seq src/matmul_seq.cpp
g++    -O2 -std=c++17 -o bin/gen_matrix src/gen_matrix.cpp
```

There is also a Makefile that does the same thing, if you prefer plain make:

```bash
make              # builds everything into bin/
make matmul_mpi   # just the MPI program
make correctness  # build, then run scripts/run_correctness.sh
make benchmark    # build, then run scripts/run_benchmark.sh
make clean        # remove bin/
```

## How to run

```bash
mpirun -np 4 bin/matmul_mpi data/example1.txt              # prints C to stdout
mpirun -np 4 bin/matmul_mpi data/example1.txt -o C.txt      # writes C to a file
mpirun -np 4 bin/matmul_mpi data/large.txt -o /dev/null --time   # just print timings
```

To run the sequential version instead:

```bash
bin/matmul_seq data/example1.txt -o C_ref.txt
```

## Generating test data

The generator uses mt19937 with a fixed seed, so the same command always
produces the exact same file:

```bash
bin/gen_matrix <m> <n> <p> <seed> <outfile> [maxabs]
bin/gen_matrix 1000 1000 1000 12345 data/generated/large.txt
```

Entries are random integers between -9 and 9 (maxabs defaults to 9, you can
change it). The benchmark script generates its own input files on the fly,
which is why data/generated/ is not checked into the repo.

## Verification

```bash
bash scripts/run_correctness.sh        # writes results/correctness.txt
```

This checks correctness in two ways:

1. It runs the two worked examples from the question paper, plus the edge
   cases the assignment specifically calls out (n = 1, m = 1, p = 1), and
   compares the output against a hand-computed expected file.
2. It generates random matrices and compares the MPI output against
   matmul_seq, using shapes that cover: square matrices, n divisible by P, n
   NOT divisible by P, tall matrices (m much bigger than n), wide matrices (n
   much bigger than m), and single row / single column inputs.

All of this runs at P = 1, 2, 4, and 8.

## Benchmark

```bash
bash scripts/run_benchmark.sh
```

This sweeps four input sizes across P = 1, 2, 4, 8. Each run is repeated
three times and only the fastest is kept, since a shared cluster occasionally
gives you a slow run for no real reason. It produces:

| File | Contents |
|------|----------|
| results/benchmark_raw.csv | every single run: scatter, compute, reduce and total time |
| results/benchmark_log.txt | a readable transcript of the whole sweep |
| results/report_tables.md  | the four report tables, ready to paste into a writeup |
| results/speedup.png       | a speedup vs P graph |

You can override the number of repeats and the seed:
`REPS=5 bash scripts/run_benchmark.sh`.

The four sizes were picked to match what the assignment asks for. Small and
Medium have n that does NOT divide evenly by 4 or 8. Large and Very large
divide evenly. So both the "divisible" and "not divisible" cases show up at
realistic sizes, not just in the small correctness tests:

| Category | A | B | compared to the paper's "1000x1000 or more" |
|----------|---|---|------------------------------------|
| Small | 500x500 | 500x500 | below it, used as a contrast case |
| Medium | 1000x1000 | 1000x1000 | matches it exactly |
| Large | 2000x2000 | 2000x2000 | 2x |
| Very large | 4000x4000 | 4000x4000 | 4x |

The assignment says the timing range should be "1000 x 1000 or more", so
Medium sits right on that number and the two bigger sizes go above it. Small
is deliberately below that range on purpose: at n = 500 the whole run finishes
before MPI even finishes starting up, so the speedup barely moves off 1. That
is not a bug, it is actually the row that makes the communication-vs-computation
comparison meaningful, since here communication overhead dominates.

The 3x3 size mentioned in the paper ("for manual verification") is not meant
to be timed at all, it is already covered by the worked examples in data/.

The "n divisible by P" vs "n not divisible by P" requirement is really a
correctness property, not a timing one, so it is tested in
run_correctness.sh instead: it runs 100x64x80 (divides evenly) against
100x63x80 (does not) at every process count. Small also happens to not divide
evenly by 4 or 8 at full size, as an extra check.

For reference, the largest case (4000x4000) is a 75 MB input file, takes
about 3.3 seconds to generate, and needs about 122 MB of accumulator memory
per process.

Benchmark inputs are generated on the fly into data/generated/ and are not
stored in the repo, since the seed already makes them reproducible and
committing hundreds of MB of text files would not be useful. The files that
ARE committed under data/ are just the small correctness cases (see
Verification above).

## Running on the cluster

```bash
sbatch scripts/job_q2.slurm      # run this from inside the Q2 directory
squeue -u $USER
```

The job requests 8 tasks on a single node, then builds the code, runs the
correctness checks, and runs the full benchmark, all in one submission.
Everything ends up in results/.

## Notes on the implementation

**A is stored transposed.** The master process reads A into an n x m buffer
instead of m x n, so that column k is one contiguous block in memory. This
means MPI_Scatterv can send each process its columns directly, with no extra
packing step needed. B is already stored row by row, so its rows are already
contiguous.

**Handling an uneven split.** With n column-row pairs spread over P
processes, the first (n mod P) processes get one extra pair each. If P is
bigger than n, the extra processes just get zero pairs, contribute a matrix
of all zeros to the reduce step, and the final answer is still correct. This
is tested with P = 16 against n as small as 1.

**Using long long for accumulation.** The matrix entries are integers, but
once you multiply and sum n terms for an m x p matrix, the values can
overflow 32 bits well before you even reach the large test sizes. So both the
local accumulator and the MPI_Reduce use MPI_LONG_LONG instead of a regular
int.

**The compute kernel is blocked/tiled, and this matters a lot.** The obvious
way to write the loop (k on the outside, then i, then j) reads and writes the
entire matrix C once for every value of k. That works out to only one
multiply-add for every 16 bytes of memory traffic on C, so the program ends
up limited by memory bandwidth instead of by the CPU. Since every process on
a machine shares the same memory bus, adding more processes does not help at
all in that case. On an 8-core test machine at n = 2000, this unblocked
version actually got slower with more processes: speedup at P = 8 was 0.80,
and the compute time barely changed as P increased.

Instead, the code processes C in 64x256 tiles, running through all values of
k for one tile before moving to the next. This cuts down memory traffic on C
a lot. After this change, the same test gave a speedup of 3.11 at P = 8, with
compute time dropping from 1.22 seconds down to 0.38 seconds as P went from 1
to 8. The sequential version uses the exact same kernel, so the comparison
between them stays fair. Zero entries in A also let the code skip a chunk of
work entirely.

**Memory cost.** This is the real downside of this method: every single
process needs its own full m x p accumulator, so total memory used is P times
m times p, not just m times p. At 2000x2000 with 8 processes that means 8
copies of a 32 MB matrix. The Row-Row method does not have this problem.

**Communication cost.** The scatter step moves n times (m + p) integers in
total, since each process only receives what it actually needs. The reduce
step moves m times p values from every process, and this cost does not
depend on n at all. So as P grows, the reduce step becomes the bottleneck.
This is exactly the effect you can see in the efficiency numbers in the
benchmark table.
