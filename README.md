# Pinwheel Scheduling

This repository contains tools and certificates for real-period pinwheel
scheduling. Each row gives a sufficient condition for an instance with $n$
tasks to admit a periodic schedule of length **less than $2^{n+1}$**.
Both the density bound and the minimum period include equality.

| Density at most | Minimum period | Density files (words) | Potential file (words) | Total words |
| --- | --- | --- | --- | ---: |
| 5/6 | 1 | [D1–D7](packing_plans/proof_5_6/) (1,479) | [P8](packing_plans/proof_5_6/P8.txt) (3,914) | 5,393 |
| 17/20 | 4 | [D1–D8](packing_plans/proof_17_20/) (1,562) | [P9](packing_plans/proof_17_20/P9.txt) (7,831) | 9,393 |
| 13/15 | 5 | [D1–D10](packing_plans/proof_13_15/) (12,061) | [P11](packing_plans/proof_13_15/P11.txt) (58,792) | 70,853 |

The 28 certificate files contain 85,639 words in total.

## Instances, schedules, and domination

A real-valued **instance** is a sequence of task periods
$A=(a_1,\ldots,a_n)$ with $1\leq a_1\leq\cdots\leq a_n$. Its **dimension** is $n$.
A **schedule** assigns one task to each day. It is **valid** for $A$ if, for
every task $i$ and positive integer $\ell$, task $i$ occurs at least $\ell$ times
in every block of $\lceil\ell a_i\rceil$ consecutive days. An instance is
**schedulable** if it has a valid schedule.

The **density** of task $i$ is $d_i=1/a_i$, and
$\mathbf d=(d_1,\ldots,d_n)$ is the **density vector**, ordered
$d_1\geq\cdots\geq d_n>0$. The **density** and **potential** of the instance are
$\mathrm D(A)=\sum_{i=1}^n d_i$ and
$\mathrm P(A)=\sum_{i=1}^{n-1}d_i=\mathrm D(A)-d_n$, respectively.

A word $w$ using exactly the first $n$ letters represents a **periodic schedule**
$S_w$ by repeating the word indefinitely. For example, `AABACB` repeats tasks
1, 1, 2, 1, 3, 2. A schedule **dominates** an instance if it is valid for that
instance. The **dominance box** $B(w)$ is the product of the admissible task-density
intervals for $S_w$, before imposing the ordering of densities. A finite family
of words dominates a domain if every density vector in that domain belongs to
at least one of their dominance boxes.

## What the certificates cover

For a row of the table, let $B$ be the density bound and $m$ the minimum
period. All files in that row use the same ordering and rate cap
$1/m\geq d_1\geq\cdots\geq d_n>0$. The number in each filename is the
dimension $n$.

- `Dn.txt` covers the **density domain** $\mathrm D(A)\leq B$.
- `Pn.txt` covers the **potential domain** $\mathrm P(A)\leq B$.

We write $\mathcal D_n$ and $\mathcal P_n$ for the 5/6 domains. The superscripts
$(4)$ and $(5)$ indicate the corresponding minimum periods for 17/20 and 13/15.

### Folding and the period bound

Let $k$ be the dimension of the potential file in the chosen row.
For $n<k$, use the density file directly. For $n\geq k$, the density bound
implies $\mathrm P(A)\leq B$. At each dimension $r>k$, let $x\leq y\leq z$ be the three
smallest task densities. Replace $x,y$ by a single task of density $2y$ and
reorder. The potential decreases by $\min(z,2y)-y\geq0$. Since the potential
before the fold is at least $(r-1)y$, the new density satisfies
$2y\leq 2B/(r-1)\leq 2B/k\leq 1/m$. Thus the minimum period is preserved.

At dimension $k$, choose a dominating word from the potential file. Reverse
each fold by alternating the occurrences of the merged task between its two
children. In any window of $h$ days each child receives at least
$\lfloor\lfloor 2hy\rfloor/2\rfloor=\lfloor hy\rfloor$ occurrences, enough
for both children. If the merged task occurs an odd number of times per
period, repeat the word twice to complete the alternation.

Each unfolding adds one task and at most doubles the period. Thus the ratio
of period length to $2^n$ cannot increase. The largest ratios in the files
are $252/2^7=63/32$ for 5/6 (D7), $1008/2^9=63/32$ for 17/20 (P9), and
$4080/2^{11}=255/128$ for 13/15 (P11). All three are strictly below 2.

## Installation

Run the commands below from the project directory. Python 3.10 or newer is
required. Use [uv](https://docs.astral.sh/uv/) to install the Python
dependencies, including pySMT and Z3.

```sh
uv sync
```

The C++ programs require CMake 3.16 or newer, a C++20 compiler, and Boost with
`program_options`. On Debian or Ubuntu, install them with

```sh
sudo apt install build-essential cmake libboost-dev libboost-program-options-dev
```

Build the programs in Release mode.

```sh
uv run cpp-build
```

You can also invoke CMake directly.

```sh
cmake -S cpp_src -B cpp_build -DCMAKE_BUILD_TYPE=Release
cmake --build cpp_build --parallel
```

## Verifying the supplied proofs

After building the C++ programs, run the command for each bound you want
to verify.

```sh
uv run check-proofs-5-6
uv run check-proofs-17-20
uv run check-proofs-13-15
```

Each checker processes its files in order, from D1 to the final potential
file. For each file, the [Python prover](pinwheel_scheduling_packing_prover.py)
recomputes every dominance box from its word and submits **one query to Z3**
through pySMT. The query asks whether an ordered density vector lies in the
specified domain and outside every box. It uses exact rational coefficients
and preserves strict and inclusive endpoints.

An unsatisfiable query proves coverage. A satisfying assignment identifies
a gap in the supplied family. Another schedule might still cover that vector.
The checkers disable schedule construction and return a nonzero exit status
if any check fails. They report counts, maximum word lengths, elapsed time
and the largest ratio of word length to `2**dimension`.

The three commands check 8, 9 and 11 files, respectively. Large queries can
take a long time, especially P11 with 58,792 words. For a quick installation
check, verify just the three words in [D2](packing_plans/proof_5_6/D2.txt).

```sh
uv run python pinwheel_scheduling_packing_prover.py \
  --dimension 2 --density-bound 5/6 \
  --certificate packing_plans/proof_5_6/D2.txt --recompute-boxes --max-steps 0
```

## Using the prover

Use `--help` to list the available options.

```sh
uv run python pinwheel_scheduling_packing_prover.py --help
```

The following command checks $\mathcal P_9^{(4)}$ on its own.

```sh
uv run python pinwheel_scheduling_packing_prover.py \
  --dimension 9 --potential-bound 17/20 --max-density 1/4 \
  --certificate packing_plans/proof_17_20/P9.txt --recompute-boxes --max-steps 0
```

All bounds are parsed as exact fractions. `--min-density` is strict,
while `--max-density`, `--density-bound`, and `--potential-bound`
are inclusive. Use either `--density-bound` or `--potential-bound` to choose the
quantity bounded. The default is `--density-bound 5/6`.

Certificate files contain one word per line, optionally followed by the
coordinate bounds of its dominance box, as in the paper's example
`AABACB,<1/2,<=1/3,<=1/6`. Here the first density bound is strict, while the
other two include their endpoints. Use `--recompute-boxes` to recompute dominance
boxes from the words. Otherwise the prover trusts complete annotations.
`--max-steps 0` checks domination without searching for additional words.
An undominated density vector gives a nonzero exit status.

With a positive step limit, the prover tries to construct a dominating word for
each undominated density vector. On success, `--write-certificate FILE` writes all words
used, including supplied words. `--partial-certificate FILE` appends newly found words
as the search proceeds. Use `--word` and `--certificate` to supply the initial
family. The `--library` option supplies words for constructing new schedules.
The default search library is [combined.txt](packing_plans/combined.txt).

The C++ tools can also find a dominating word for a given density vector or
compute the dominance box of a word directly.

```sh
./cpp_build/packing_schedule_find 1/2 1/2
./cpp_build/packing_schedule_quality AABACB
```
