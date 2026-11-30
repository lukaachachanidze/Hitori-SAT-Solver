# Hitori-SAT-Solver
Python project for solving Hitori puzzle using SAT solver.
for Course Propositional and Predicate Logic

## about Hitori
Hitori is puzzle played on grid of numbers. The goal is to shade some cells s.t:
1. No number appears twice in any row or column among unshaded cells
2. shaded cells cannot be horizontaly or vertically adjacent
3. All unshaded cells remain connected.
## Project goal
 the program will read Hitori puzzle, convert it into SAT problem, use Glucose solver
 and display the result.Input is a n x n grid of numbers.Problem is to decide if there is a way to choose black cells so that all three hitori rules are satisfied.


## SAT encoding

For n x n hitori puzzle i use one SAT variable for each cell

Variable is true if the cell is black and false if it is white

### 1. Duplicate numbers

If two cells in same row or column contain the same number atleast one of them must be black.

For cells a and b, i add the clause:

a or b

### 2. Adjacent black cells

Two black cells cannot be horizontally or vertically adjacent

For each pair of neighboring cells a and b, i add:

not a or not b

### 3. Connected white cells

All white cells must be connected

I introduce additional variables to choose one white cell as the root. Exactly one root is selected

Then i use reachability variables to represent which cells can be reached from the root after certain number of steps

At step 0 only the root is reachable. At later steps cell can be reachable only if it was already reachable or one of its neighbors was reachable in the previous step

Reachable cells must be white and every white cell must be reachable by the final step


### alternative encoding

Another way to check connectivity would be using flow between white cells. I used reachability variables instead because it was easier for me to understand and implement
and we covered flow in ADS2 quite recently


### DIMACS CNF

Generated clauses are saved in output.cnf using DIMACS format

First line contains the number of variables and clauses. Each clause is written on a separate line and ends with 0

## How to Run

The project uses Python 3 and Glucose 4.2.1.

I developed and tested it on Windows using WSL (Ubuntu) to run Glucose, but it can also run directly on linux without wsl if glucose is available on PATH


To run the program:

1. Make sure Python 3 and Glucose 4.2.1 are installed
2. Glucose should be installed and available on PATH
3. Open terminal in the project folder
4. Run:

   windows: py main.py
   on linux: python3 main.py

5. Enter the name of a puzzle file for example:

   example.in

The program reads the file from the instances folder generates output.cnf and runs Glucose

If the puzzle is satisfiable it prints solution with X representing black cells. Otherwise it prints that no solution exists
for larger puzzles solving takes more time.
## Input Format

Each puzzle is stored in a text file inside the instances folder

Numbers are separated by spaces and the number of rows must equal the number of columns.

For example:

    1 1 3
    2 3 1
    3 2 2

## testing
 I tested program with several hitori puzzles

- example.in: Small 3x3 puzzle. Solver finds a solution
- example4X4.in: Larger 4x4 puzzle with repeated numbers. Solver finds a solution
- noduplicates.in: 3x3 puzzle without repeated numbers. Solver finds a valid solution (one of them)
- notsat.in: 2x2 puzzle with all numbers equal to 1. The solver reports that no solution exists
- example6X6.in: 6x6 puzzle with repeated numbers. Solver finds a solution
- notsat6X6.in: 6x6 puzzle with all numbers equal to 1. No solution exists
- example8X8.in: 8x8 puzzle with repeated numbers. Solver finds a solution
- example10X10.in: 10X10 puzzle with repeated numbers. Solver finds a solution
- example20X20.in: 20x20 Hard puzzle from puzzle-hitori.com puzzle ID 6506184 https://www.puzzle-hitori.com/?size=11
- example30X30.in: 30x30 Easy puzzle from power-puzzles.com https://www.power-puzzles.com/puzzles/hitori/play?seed=hitori-easy-30x30-23b21e9a

All ten tests gave the expected SAT or UNSAT results

## Experiments

I tested program on different puzzle sizes from 2x2 to 30X30. I used time command in ubuntu to measure how long Glucose takes

- 2x2: UNSAT, 59 clauses, 0.020s
- 3x3: SAT, 240 clauses, 0.023s
- 3x3 without duplicates: SAT, 238 clauses, 0.025s
- 4x4: SAT, 711 clauses, 0.025s
- 6x6: SAT, 3397 clauses, 0.044s
- 6x6 UNSAT: 3571 clauses, 0.014s
- 8x8: SAT, 10521 clauses, 0.059s
- 10x10: SAT, 25441 clauses, 0.167s
- 20X20: SAT, 402103 clauses, 2.034s
- 30X30: SAT,  2029424 clauses, 10.602s (real time)
for larger puzzles i used existing hitori instances from puzzle-hitori.com and power-puzzles.com. i messured solving time using
time glucose output.cnf command. as we can see 30X30 puzzle took more than 10 seconds.

