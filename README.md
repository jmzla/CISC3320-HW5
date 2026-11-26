# CISC 3320 - Homework 5
## Memory Allocator Simulator

Author: Jiaming Zhu

## Project Description

This project simulates a memory allocator using Python. The default memory pool size is 1000 bytes.

The program supports first-fit, best-fit, and worst-fit allocation policies.

## Design Questions

### 1. Representation

I use a list of dictionaries to store memory blocks. Each block contains a start address, size, and name. A block with no name is free.

The blocks are stored in address order.

### 2. Search

First-fit selects the first free block that is large enough.

Best-fit selects the smallest free block that is large enough.

Worst-fit selects the largest free block that is large enough.

If two blocks have the same size, the block with the lower address is selected.

### 3. Coalescing

When a block is freed, the program checks its neighboring blocks. If neighboring blocks are also free, they are merged into one larger block.

### 4. Edge Cases

The program handles invalid sizes, duplicate names, unknown names, double free, and requests that are too large.

If a request exactly matches a free block, no extra free block is created.

Invalid operations do not change the memory pool.

### 5. Invariant

The total used memory plus the total free memory must equal the pool size.

Memory blocks must not overlap, and every block must have a positive size.

## Fragmentation Formula

External Fragmentation = (1 - Largest Hole / Total Free Memory) * 100

If there is no free memory, fragmentation is reported as 0%.

This simulator does not use memory alignment or block headers.

## Environment

- Debian Linux
- Python 3.11.2

## How to Run

Run the simulator with the default pool size:


python3 allocator.py

Run the simulator with a custom pool size:


python3 allocator.py 500

## Commands

- alloc A 200 : Allocate 200 bytes to A.
- free A : Free block A.
- policy first : Use first-fit.
- policy best : Use best-fit.
- policy worst : Use worst-fit.
- stats : Show memory statistics.
- map : Show all memory blocks.
- exit : Exit the program.

## Testing

Run the test program:

python3 test_allocator.py

The test program checks all three allocation policies, exact fit, coalescing, error handling, and memory invariants.

The test results are included in comparison_report.txt.

## PyShell Integration

The allocator functions can be imported into PyShell. If there is not enough memory, the allocation fails and the memory pool stays unchanged.

A lock would be needed if multiple threads shared the same memory pool.
