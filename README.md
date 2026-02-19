*This project has been created as part of the 42 curriculum by mn-miass.*

---

## Description

push_swap is a program that sorts a list of integers using only two stacks (commonly named `a` and `b`) and a restricted set of operations. The goal of the project is to produce a sequence of operations that will sort the numbers in ascending order while minimizing the number of operations performed.

The project emphasizes:
- Understanding of stack manipulation and in-place algorithms.
- Algorithmic choices to reduce the number of operations (different strategies for small and large input sizes).
- Robust input validation and stable memory management.

---

## Instructions


Typical steps to build and run:

1. Build
   If a Makefile is included:
   ```bash
   make
   ```

3. Run `push_swap`
   - Single-line input:
     ```bash
     ./push_swap 3 2 1 4
     ```
     Output: a list of operations (one per line) that will sort the input.
   - Quoted single argument (common at 42):
     ```bash
     ./push_swap "3 2 1 4"
     ```

4. (Optional) Verify with `checker`
   If your repo includes `checker`, you can pipe `push_swap` output into it:
   ```bash
   ./push_swap 3 2 1 4 | ./checker 3 2 1 4
   ```
   `checker` should print `OK` if the operations sort the list, or `KO` otherwise.

5. Clean
   ```bash
   make clean
   make fclean
   ```

Notes:
- For memory checks, run the program under Valgrind (if installed):
  ```bash
  valgrind --leak-check=full ./push_swap 3 2 1 4
  ```

---

## Usage examples

- Minimal example:
  ```bash
  ./push_swap 2 1
  # output:
  # sa
  ```

- Larger example:
  ```bash
  ./push_swap 5 2 3 1 4
  # rra
  # rra
  # pb
  # ra
  # ra
  # pb
  # pa
  # pa
  ```


---

## Resources

Classic references and reading to understand the problem and common solutions:

- Sorting algorithms overview — [Wikipedia: Sorting algorithm](https://en.wikipedia.org/wiki/Sorting_algorithm)
- Turk algorithm explenation - [Push_Swap Turk algorithm explained in 6 steps](https://pure-forest.medium.com/push-swap-turk-algorithm-explained-in-6-steps-4c6650a458c0)

AI usage disclosure:
- I used an AI assistant (ChatGPT) to draft and structure this README
- AI was NOT used to write, modify, or test the actual project source code in this repository

---
