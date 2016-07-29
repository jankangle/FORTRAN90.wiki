## New
This program solves a linear system of equations using the Gauss-Seidel iterative method.

You **require** 3 input files. "array.dat", "c.dat", and "guess.dat". They can be named whatever you like but their purpose is stated below.

"array.dat" is the A matrix of Ax=b

"c.dat" is the b vector of Ax=b

"guess.dat" is the initial guess of x vector of Ax=b

The array.dat matrix must have non-zero elements in the diagonal

Convergence is guaranteed if matrix is either diagonally dominant,symmetric or positive definite

requires nrtype.f90, nrutil.f90 and nr.f90

Compile with the following command:

gfortran -O3 nrtype.f90 nrutil.f90 nr.f90 best.f90 -o solver.o

Input the size of the matrix when you start the program
Settings:
Precision: 1.0x10^-7 for the error in the iterations


## OLD
The difference between the new program and the old program:

You **require** 3 input files. "array.dat", "c.dat", and "guess.dat". The files must be named those.
Input the size of the matrix when prompted at the start of the program however you 
**must** adjust the "i" to the size of the matrix only in the main program and you
**must** adjust the formatting the subroutine "printmatrixbig" and "printmatrixU"

Settings:
Precision: 1.0x10^-7 for the error in the iterations
