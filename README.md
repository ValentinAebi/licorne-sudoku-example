# Sudoku solver

A backtracking-free sudoku solver, written in [Licorne](https://github.com/ValentinAebi/licorne-lang) (follow the link to install the Licorne compiler).

Run: `java -jar .\licorne-compiler.jar run -args=[../grids/grid1.txt]` (replace `grid1.txt` with `grid<n>.txt` to run it on another grid)

To see the available compiler options: `java -jar licorne-compiler.jar help`

## Resolution algorithm
The solver implements the following two strategies:
- For every empty cell, the candidates are the numbers that are not forbidden by the already filled cells in the same conflict groups (row, column, and square).
  When a cell has a single candidate left, this candidate is chosen and the candidate lists of the conflicting cells are updated.
- For every conflict group, for a given value `a` that has not yet been assigned to a cell in the group, if `a` is a candidate for only one cell in the group,
  then `a` is assigned to this cell. Again, the candidate lists of the conflicting cells are updated.

This algorithm uses neither brute-force backtracking nor more advanced resolution strategies like considering the intersections of conflict groups.
It is thus not guaranteed to succeed on all valid grids. Its behavior on malformed sudoku grids is undefined.


## References
The sudoku grids in [./grids](./grids) were taken from https://projecteuler.net/project/resources/p096_sudoku.txt.
