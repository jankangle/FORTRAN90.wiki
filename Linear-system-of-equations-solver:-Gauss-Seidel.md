Program: Linear system of equations solver: Gauss-Seidel
Author: Jonathan Kung
May 3 2016
Version 1.1
This program solves a linear system of equations using the Gauss-Seidel iterative method
You require 3 input files. "array.dat", "c.dat", and "guess.dat"
"array.dat" is the A matrix of Ax=b
"c.dat" is the b vector of Ax=b
"guess.dat" is the initial guess of x vector of Ax=b
The array.dat matrix must have non-zero elements in the diagonal
Convergence is guruanteed if matrix is either diagonally dominant,symmetric or positive definite
requires nrtype.f90, nrutil.f90 and nr.f90

Compile with the following command:

gfortran nrtype.f90 nrutil.f90 nr.f90 best.f90 -o solver.o

Must adjust the "i" to the size of the matrix only in the main program
Must adjust the formatting the subroutine "printmatrixbig" and "printmatrixU"

Settings:
Precision: 1.0x10^-7 for the error in the iterations
