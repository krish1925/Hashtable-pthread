# Hash Hash Hash

Implementation of a thread-safe hash table using pthread mutexes, with two versions:

- **v1** — correctness first: a single mutex guards the entire hash table. Simple and thread-safe, but serializes all writes.
- **v2** — performance first: per-entry (striped) mutexes allow threads to modify different parts of the table concurrently while remaining race-free.

Correctness is verified with `test_lab3.py` and the included tester; v2 is benchmarked against the base (unsynchronized) table and v1.

## Building

From the repository root:

```bash
make
```

This produces the `hash-table-tester` executable.

## Running

```bash
./hash-table-tester -t <threads> -s <entries>
```

For example:

```bash
./hash-table-tester -t 8 -s 50000
```

Output reports generation time plus the runtime of the base table, v1, and v2, along with a missing-entry count for each:

```
Generation: 78,170 usec
Hash table base: 497,843 usec
  - 0 missing
Hash table v1: 1,799,294 usec
  - 0 missing
Hash table v2: 203,676 usec
  - 0 missing
```

## Implementation notes

### First implementation (v1)

`hash_table_v1_add_entry` locks a single table-wide mutex for the duration of each insertion. This prevents concurrent modifications (and thus missing entries) but removes parallelism: v1 is slower than even the base table because every add is serialized.

### Second implementation (v2)

`hash_table_v2_add_entry` uses fine-grained locking: each hash table entry has its own mutex, so threads modifying different buckets proceed in parallel. In the sample runs in the lab report v2 is several times faster than the base table and dramatically faster than v1, approaching `basetime / (num_cores - 1)` scaling.

## Cleaning up

```bash
make clean
```

Removes the generated executable and object files.
