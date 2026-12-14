# Pattern Matching: Naive vs. KMP Automaton

An educational Python implementation inspired by the research paper
**"On the Practical Power of Automata in Pattern Matching"** by Ora
Amir, Amihood Amir, Aviezri Fraenkel, and David Sarne (2024).

## Project Overview

This project explores the practical performance of different algorithms
for finding patterns in text. It compares:

-   **Exact pattern matching:** Naive matching vs. the
    Knuth--Morris--Pratt (KMP) algorithm.
-   **Parameterized pattern matching:** a naive parameterized matcher
    vs. a parameterized KMP-style automaton.

The program checks whether the algorithms return the same matching
positions and measures their execution times. It also allows the user to
enter a custom text and pattern and runs an additional experiment on
randomly generated text.

> **Note:** This is a simplified educational implementation inspired by
> the paper. It is not a complete reproduction of the paper's C++
> experiments.

## Research Paper

**Title:** On the Practical Power of Automata in Pattern Matching\
**Authors:** Ora Amir, Amihood Amir, Aviezri Fraenkel, and David Sarne\
**Journal:** SN Computer Science, 2024\
**DOI:**
[10.1007/s42979-024-02679-7](https://doi.org/10.1007/s42979-024-02679-7)\
**Publisher:** Springer

The paper investigates the practical performance of naive and
automaton-based algorithms for exact and parameterized pattern matching
under different experimental settings.

## Features

-   Exact matching using the Naive algorithm.
-   Exact matching using KMP.
-   Parameterized matching using a naive algorithm.
-   Parameterized matching using a KMP-style automaton.
-   Runtime measurement using the median of repeated runs.
-   Comparison of the matching positions returned by both algorithms in
    each task.
-   Custom text and pattern input through the terminal.
-   A random-text experiment with configurable text length, pattern
    length, and alphabet size.
-   Automated correctness testing, including exhaustive small-input
    cases and random test cases.

## Requirements

-   Python 3.x
-   No external Python packages are required if the implementation uses
    only Python's standard library.

## How to Run

1.  Download or clone the project.
2.  Open a terminal in the project folder.
3.  Run:

``` bash
python pattern_matching_experiment_v2.py
```

If your system uses `python3` instead, run:

``` bash
python3 pattern_matching_experiment_v2.py
```

Follow the terminal prompts to enter a text and a pattern, then provide
the settings requested for the random-text experiment.

## How It Works

### 1. Exact Pattern Matching

Exact matching searches for occurrences where every character in the
text segment is identical to the corresponding character in the pattern.

The project compares: - **Naive:** checks possible starting positions
directly. - **KMP:** preprocesses the pattern using a prefix table to
avoid repeating unnecessary comparisons.

### 2. Parameterized Pattern Matching

Parameterized matching checks whether two strings have the same
repetition structure, even when their actual symbols are different.

For example, `aba` and `xyx` have the same repetition structure: - The
first and third symbols are equal. - The middle symbol is different.

The project compares a naive parameterized matcher with a KMP-style
automaton implementation.

### 3. Performance Measurement

The program measures the execution time of each algorithm over repeated
runs and uses the median to reduce the effect of unusually short or long
measurements.

It also checks whether the algorithms return identical matching
positions. Runtime results can vary depending on the computer, Python
version, and input data.

## Testing

The implementation was checked using: - Custom examples with matching
and non-matching patterns. - Repeated-character examples. - Exhaustive
tests over small text and pattern combinations. - Additional randomly
generated test cases.

The recorded automated test run passed **18,806 test cases**: - 13,806
exhaustive cases. - 5,000 random cases.

These results provide evidence that the implementations agree on the
tested inputs; they are not a formal proof of correctness for every
possible input.

## Experimental Scope and Simplifications

The original paper includes a broader experimental study, including
systematic parameter variations and case studies involving DNA and image
data.

This project focuses on a smaller, reproducible educational
experiment: - It uses Python rather than the paper's C++
implementation. - It measures the median of repeated runs. - It accepts
custom input and generates random text. - It does not reproduce the
paper's complete parameter sweeps. - It does not implement the DNA and
image-data case studies. - Its random-text experiment is not intended to
reproduce every data-generation condition used in the paper.

Therefore, the project's runtime measurements should be treated as
results from this implementation and environment, not as a reproduction
of the paper's reported results.

## Example of Parameterized Matching

Text: `abacaba`\
Pattern: `xyx`

The pattern `xyx` matches substrings with the same equality structure as
`aba`. The program reports the matching positions found by both
parameterized algorithms and checks whether their outputs agree.

## Project Structure

``` text
.
├── pattern_matching_experiment_v2.py   # Main implementation and experiments
├── test_parameterized.py               # Automated correctness tests (if included)
└── README.md                            # Project documentation
```

If the test file is not included in your repository, remove it from this
structure or add the file before publishing.

## Limitations

-   The implementation is intended for learning and experimentation, not
    production-scale text processing.
-   Timing results from small inputs may be affected by measurement
    overhead.
-   The random experiment does not guarantee that the generated pattern
    occurs in the generated text.
-   The project does not cover all datasets or experimental
    configurations from the research paper.

## Conclusion

This project provides a practical comparison of naive and
automaton-based approaches to exact and parameterized pattern matching.
It demonstrates how algorithm performance can differ depending on the
matching problem and input, while keeping the implementation small
enough to study and run from the terminal.

## Reference

Amir, O., Amir, A., Fraenkel, A., & Sarne, D. (2024). *On the Practical
Power of Automata in Pattern Matching*. SN Computer Science, 5, Article
400.\
https://doi.org/10.1007/s42979-024-02679-7
