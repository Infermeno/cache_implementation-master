# Cache Implementation (LRU Replacement Policy)

## Overview

This project implements a **cache memory simulator in C++** that models how a CPU cache works.
It supports **set-associative cache architecture** and uses the **Least Recently Used (LRU)** replacement policy to decide which cache block should be replaced during a cache miss.

The simulator reads memory addresses (in hexadecimal) and determines whether each access results in a **cache hit or miss**.

---

## Features

* Set-associative cache simulation
* LRU (Least Recently Used) replacement policy
* Hexadecimal address handling
* Address decomposition into:

  * **Tag**
  * **Set index**
  * **Block offset**
* Hit and miss detection
* Final **cache hit rate calculation**

---

## Cache Parameters

The program takes three inputs:

```
cache_size block_size ways
```

Where:

| Parameter  | Description                              |
| ---------- | ---------------------------------------- |
| cache_size | Cache size in KB                         |
| block_size | Size of each block                       |
| ways       | Associativity (number of blocks per set) |

The number of sets is calculated as:

```
sets = (cache_size * 1024) / (block_size * ways)
```

---

## Address Breakdown

Each memory address is split into three parts:

* **Tag** → Identifies the block
* **Set Index** → Determines which cache set to check
* **Offset** → Determines the position inside the block

The program converts hexadecimal addresses to **binary** before extracting these components.

---

## LRU Replacement Policy

When a **cache miss** occurs and the set is full:

1. The block that was **least recently accessed** is selected.
2. That block is replaced with the new memory block.
3. If needed, the old block is written back to memory.

The program keeps track of the **last used index** for each cache block to implement LRU.

---

## Input Format

The program reads instructions as **hexadecimal memory addresses** until the instruction `HLT` is encountered.

Example input:

```
16 4 2
0x1A3
0x2F1
0x1A3
HLT
```

---

## Output

For each memory access the program prints:

```
tag set offset
hit/miss instruction_number
```

Example output:

```
1 2 3
hit 3
```

At the end of execution it prints:

```
hit rate: X%
```

---

## Project Structure

```
cache_implementation/
│
├── cache_implemetation.cpp   # Main cache simulator implementation
└── README.md                 # Project documentation
```

---

## How to Compile and Run

### Compile

```
g++ cache_implemetation.cpp -o cache
```

### Run

```
./cache
```

Provide input via terminal or input file.

---

## Concepts Demonstrated

This project demonstrates several important computer architecture concepts:

* CPU cache design
* Set-associative caching
* Address translation
* LRU replacement algorithm
* Memory hierarchy simulation

---

## Future Improvements

Possible extensions include:

* Support for **write-through and write-back policies**
* Support for **read/write instructions**
* Visualization of cache state
* Configurable **main memory size**
* Performance statistics

---

## Author

Cache simulation project implemented in **C++** for studying **computer architecture and cache behavior**.
