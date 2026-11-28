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
 and display the result
 ## testing
 I tested program with several hitori puzzles

- example.in: Small 3x3 puzzle. Solver finds a solution
- example4X4.in: Larger 4x4 puzzle with repeated numbers. Solver finds a solution.
- noduplicates.in: 3x3 puzzle without repeated numbers. Solver finds a valid solution (one of them).
- notsat.in: 2x2 puzzle with all numbers equal to 1. The solver reports that no solution exists.

All four tests gave the expected SAT or UNSAT results.