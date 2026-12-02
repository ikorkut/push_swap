# push_swap

Sorts a list of integers using two stacks and a limited set of operations, aiming for the smallest possible number of moves. Written in C for the 42 curriculum.

## How it works

- Input is validated: non-numeric values, duplicates and integer overflow are rejected with `Error`
- Small inputs (3–5 numbers) use hand-optimised sequences
- Larger inputs use a **pivot-based partitioning** strategy between stack A and stack B

Available operations: `sa sb ss pa pb ra rb rr rra rrb rrr`

## Build & run

```bash
make
./push_swap 3 2 5 1 4
```

### Bonus: checker

Reads operations from standard input and prints `OK` if the stack ends up sorted, `KO` otherwise.

```bash
make bonus
ARG="3 2 5 1 4"; ./push_swap $ARG | ./checker $ARG
```

## What I learned

Algorithm design under constraints, complexity analysis, input validation and careful memory management in C.
