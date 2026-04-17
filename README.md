# RV Sparse Coding Challenge

This repository contains a C implementation of sparse matrix-vector multiplication with a built-in randomized test harness.

## What This Program Does

The core function, `sparse_multiply`, takes a dense matrix `A` and vector `x`, then:

- Builds a CSR (Compressed Sparse Row) representation of `A`
- Computes `y = A * x`
- Returns the total number of non-zero elements (`out_nnz`)

The `main` function stress-tests the implementation over 100 randomized matrix sizes and sparsity levels, comparing against a dense reference multiplication.

## File

- `challenge.c`: implementation + test harness

## Build and Run

```bash
gcc -lm -o run challenge.c
```

```bash
./run
```

## Expected Output

You should see one line per iteration in this format:

```text
Iter XX [rows x cols, density=..., nnz=...]: PASS/FAIL (Max error: ...)
```

At the end, the program prints either:

- `All tests passed! (100/100 iterations passed)`
- or `Some tests failed. (...)`

The executable returns:

- `0` when all tests pass
- `1` otherwise
