# Programs
This is where you will find the necessary information on the following programs Search the program code (ie P1) to skip to that section or click the link.

1. Gauss-Siedel (P1)
2. CHANGERS (P2)
3. NewAlatFinderHEX (P3)
4. Inverse (P4)
5. NewAlatFinderFCC (P5)
6. deMon2kFinalGeomfinder (P6)
7. deMon2kINPUTgenerator (P7)
8. NWCHEMInputgenerator (P8)



***
## Gauss-Siedel (P1)

### What you need
* Requires nrtype.f90, nrutil.f90 and nr.f90
* You require 3 input files. "array.dat", "c.dat", and "guess.dat". They can be named whatever you like but their purpose is stated below.

"array.dat" is the A matrix of Ax=b

"c.dat" is the b vector of Ax=b

"guess.dat" is the initial guess of x vector of Ax=b
### Additional Information
* The array.dat matrix must have non-zero elements in the diagonal
* Convergence is guaranteed if matrix is either diagonally dominant,symmetric or positive definite
* Input the size of the matrix when you start the program 
* Settings: Precision: 1.0x10^-7 for the error in the iterations

### Compiling Information
`gfortran -O3 nrtype.f90 nrutil.f90 nr.f90 best.f90 -o solver.o`