*This project has been created as part of the 42 curriculum by julasne, redazzou.*

# push_swap

## Description

`push_swap` sorts a list of integers using two stacks, `a` and `b`, and a limited set of
operations: `sa sb ss pa pb ra rb rr rra rrb rrr`. It prints on the standard output the list of
operations that sorts stack `a` in ascending order, smallest number on top, using as few
operations as possible.

The program embeds four strategies:

| Flag | Strategy | Complexity (operations) |
|------|----------|-------------------------|
| `--simple` | Minimum extraction | O(n²) |
| `--medium` | Chunk sort | O(n√n) |
| `--complex` | Radix sort | O(n log n) |
| `--adaptive` (default) | Chosen from the disorder of the input | see below |

## Instructions

```sh
make
./push_swap 2 1 3 6 5 8
./push_swap --complex "4 67 3 87 23"
./push_swap --bench $(shuf -i 0-9999 -n 500) > /dev/null
```

- Flags are given before the numbers. Numbers can be separate arguments or a quoted string.
- `--bench` prints on stderr the disorder, the strategy and its complexity, the total number of
  operations and the count of each operation.
- Without arguments the program prints nothing. On invalid input (not an integer, out of
  `int` range, duplicate, unknown flag) it prints `Error` on stderr.
- `make clean`, `make fclean` and `make re` are available.

## Algorithms

Values are first replaced by their rank (`0` to `n - 1`), so every strategy works on ranks.

### Disorder

Before any move, the program counts the pairs of numbers that are in the wrong order and
divides by the total number of pairs. The result is 0 for a sorted stack and 1 for a reversed
one.

### Simple, O(n²)

The minimum of `a` is brought to the top with the shortest rotation (`ra` or `rra`) and pushed
to `b`, until three numbers are left or `a` is sorted. The last three are sorted in at most two
operations, then everything is pushed back to `a`. Each extraction costs at most n/2 rotations,
so the total is O(n²) operations, with O(1) extra space. It is the best choice for very small or
almost sorted inputs.

### Medium, O(n√n)

The ranks are split into chunks of size √n. Numbers of the current chunk are pushed to `b`, the
others are rotated in `a`. Then the largest number of `b` is brought to the top with the
shortest rotation and pushed back to `a`, until `b` is empty. There are about √n passes over
`a`, each in O(n), and `b` stays roughly ordered by chunk, so the total is O(n√n) operations,
with O(1) extra space.

### Complex, O(n log n)

LSD radix sort on the binary ranks. For each bit, numbers with a `0` are pushed to `b` and
numbers with a `1` are rotated in `a`, then `b` is pushed back. There are log₂ n bits and at
most 2n operations per bit, so O(n log n) operations, with O(1) extra space. Its cost does not
depend on the input order, which makes it reliable on random data.

### Adaptive

| Input | Strategy used | Complexity |
|-------|---------------|------------|
| fewer than 10 numbers | Simple | O(n²), constant at this size |
| disorder < 0.2 | Simple | O(n²) |
| 0.2 ≤ disorder < 0.5 | Medium | O(n√n) |
| disorder ≥ 0.5 | Complex | O(n log n) |

- With fewer than 10 numbers, minimum extraction gives the fewest operations.
- With a low disorder, most numbers are already near their place, so the minimum is almost
  always close to the top and each extraction costs only a few rotations.
- With a medium disorder, chunks limit the rotations needed.
- With a high disorder, radix sort has a fixed and predictable cost.

The disorder is computed in O(n²) time with O(1) extra space, before any operation.

## Resources

- [Radix sort](https://en.wikipedia.org/wiki/Radix_sort)
- [Selection sort](https://en.wikipedia.org/wiki/Selection_sort)
- [Inversion (discrete mathematics)](https://en.wikipedia.org/wiki/Inversion_(discrete_mathematics))
- [Methods of computing square roots](https://en.wikipedia.org/wiki/Methods_of_computing_square_roots)
- [Big O notation](https://en.wikipedia.org/wiki/Big_O_notation)

### AI usage

AI was used to review the code against the subject and the Norm, help find bugs, write test
scripts, and help write this README. Every change was reviewed and tested by the team.

## Contributions

- julasne: parsing, stack operations, sorting algorithms.
- redazzou: to be completed.
