This is where you will find the necessary information on the following programs Search the program code (ie P1) to skip to that section or click the link.

1. [Gauss-Siedel (P1)](https://github.com/jankangle/FORTRAN90/wiki/Programs#gauss-siedel-p1)
2. [CHANGERS (P2)](https://github.com/jankangle/FORTRAN90/wiki/Programs#changers-p2)
3. [NewAlatFinderHEX (P3)](https://github.com/jankangle/FORTRAN90/wiki/Programs#newalatfinderhex-p3)
4. [Inverse (P4)](https://github.com/jankangle/FORTRAN90/wiki/Programs#inverse-p4)
5. [NewAlatFinderFCC (P5)](https://github.com/jankangle/FORTRAN90/wiki/Programs#newalatfinderfcc-p5)
6. [deMon2kFinalGeomfinder (P6)](https://github.com/jankangle/FORTRAN90/wiki/Programs#demon2kfinalgeomfinder-p6)
7. [deMon2kINPUTgenerator (P7)](https://github.com/jankangle/FORTRAN90/wiki/Programs#demon2kinputgenerator-p7)
8. [NWCHEMInputgenerator (P8)](https://github.com/jankangle/FORTRAN90/wiki/Programs#nwcheminputgenerator-p8)



***
## [Gauss-Siedel (P1)](https://github.com/jankangle/FORTRAN90/blob/master/Programs/Gauss-Seidel.f90)
### Purpose
Iteratively solve a linear system of equations using the Gauss-Siedel method.
### Required Information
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
* Max number of iterations is hard capped at 1000

### Compiling Information
`gfortran -O3 nrtype.f90 nrutil.f90 nr.f90 best.f90 -o solver.o`

***
## [CHANGERS (P2)](https://github.com/jankangle/FORTRAN90/blob/master/Programs/CHANGERS.f90)

### Purpose
The program can change the basis set format between any of the following programs: demon2k, Gaussian, GAMESS(US), NWChem.

### Required Information
Run the program with the initial basis set as the argument
`Ex: ./Changers.x Initialbasis`

GAMESS(US)

1. Insert the number of blocks per atom right after each atom's name (on the same line as atom name)

NWChem

1. Insert the number of blocks per atom before each atom's basis set (on the line before atom name)

2. Insert a "#" at the end of each atom's basis set

Gaussian

1. Insert the number of blocks per atom before each atom's basis set (on the line before atom name)

Demon2k

1. No changes need to be made

### Additional Information
Currently the atom supported are: Hydrogen (H), Carbon (C), Oxygen (O), Cerium (Ce)

### Compiling Information
Compile normally

***
## [NewAlatFinderHEX (P3)](https://github.com/jankangle/FORTRAN90/blob/master/Programs/NewAlatFinderHEX.f90)

### Purpose
This program is used to find a new alat for Quantum Espresso calculations.This only works for units cells that have HEX geometry.

### Required Information
* Run this program with the argument with the output file. `Ex: ./Alatfinder.x opt.out`

### Additional Information
* This is used when the calculation is set to `'vc-relax' (variable-cell)`
* This number is used to define `celldm(1) = new_alat`. This number is used to define `celldm(3) = c/a`.
* This program finds the alat and the new cell parameters in the output file and calculates the new alat

### Compiling Information
Compile normally

***

## [Inverse (P4)](https://github.com/jankangle/FORTRAN90/blob/master/Programs/Inverse.f90)

### Purpose
Take the inverse of a matrix

### Required Information
* Run this program with the argument with the output file.`Ex: ./inverse.x matrix`

### Additional Information
* It will print the inverse of the matrix on the screen

### Compiling Information
Compile Normally

***

## [NewAlatFinderFCC (P5)](https://github.com/jankangle/FORTRAN90/blob/master/Programs/NewAlatFinderFCC.f90)

### Purpose
This program is used to find a new alat for Quantum Espresso calculations.This only works for units cells that have FCC geometry.
### Required Information
* Run this program with the argument with the output file. `Ex: ./Alatfinder.x opt.out`

### Additional Information
* This is used when the calculation is set to `'vc-relax' (variable-cell)`
* This number is used to define `celldm(1) = new_alat`

### Compiling Information
Compile Normally

***

## [deMon2kFinalGeomfinder (P6)](https://github.com/jankangle/FORTRAN90/blob/master/Programs/deMon2kFinalGeomfinder.f90)

### Purpose
This program searches the demon2k output file. It will check if the geometry has converged, and if it has, take the coordinates and writes it in an output file readable by molecule visualization tools.

### Required Information
* Run this program with the argument with the output file. `Ex: ./demonFinalGeomFind.x opt.out`

### Additional Information
* The program will tell you if the geometry has converged or not.
* Output file readable by Molden, Avogadro, and Jmol

### Compiling Information
Compile Normally
***

## [deMon2kINPUTgenerator (P7)](https://github.com/jankangle/FORTRAN90/blob/master/Programs/deMon2kINPUTgenerator.f90)

### Purpose
An easy way to create a simple deMon2k input.

### Required Information
* Run this program with the argument with the output file. `Ex: ./demoninputgen.x opt.inp`
* A file with the geometry is required, in the format that is readable by Molden,Avogadro, and Jmol.
* Input geometry must be in xyz, not z-matrix

_**Settings you need to know:**_
* Title
* `AUXIS` or `BASIS`
* [Exchange-Correlation Functional](http://www.demon-software.com/public_html/support/htmlug/ug-node41.html)
* [Basis Set](http://www.demon-software.com/public_html/support/htmlug/ug-node45.html)
* [ECP](http://www.demon-software.com/public_html/support/htmlug/ug-node47.html)
* [Auxiliary Function Set](http://www.demon-software.com/public_html/support/htmlug/ug-node46.html)
* [SCFTYP](http://www.demon-software.com/public_html/support/htmlug/ug-node58.html)
* [Shift](http://www.demon-software.com/public_html/support/htmlug/ug-node64.html)
* [Grid](http://www.demon-software.com/public_html/support/htmlug/ug-node42.html)
* [Guess](http://www.demon-software.com/public_html/support/htmlug/ug-node62.html)
* [DIIS](http://www.demon-software.com/public_html/support/htmlug/ug-node65.html)
* [Optimization](http://www.demon-software.com/public_html/support/htmlug/ug-node67.html)
* [Geometry](http://www.demon-software.com/public_html/support/htmlug/ug-node35.html)
* [Multiplicity](http://www.demon-software.com/public_html/support/htmlug/ug-node51.html)
* [Charge](http://www.demon-software.com/public_html/support/htmlug/ug-node52.html)
* [Frequency](http://www.demon-software.com/public_html/support/htmlug/ug-node82.html)
* [Thermo](http://www.demon-software.com/public_html/support/htmlug/ug-node83.html)

### Additional Information
* The output from the 'demon2k final geometry finder program' can be used as the input for geometry in this program
* The program has very little safety nets, so if you make an mistake, it is advised to restart the program and try again. 
* Can do charged systems
* Single point energy, optimization, frequency analysis, thermo calculations

### Compiling Information
Compile Normally
***

## [NWCHEMInputgenerator (P8)](https://github.com/jankangle/FORTRAN90/blob/master/Programs/NWCHEMInputgenerator.f90)

### Purpose
An easy way to create a simple NWChem input.

### Required Information
* Run this program with the argument with the output file. `Ex: ./nwcinputgen.x opt.inp`
* A file with the geometry is required, in the format that is readable by Molden,Avogadro, and Jmol.

_**Settings you need to know:**_
* Title
* Total Memory (In MB)
* Geometry
* Basis Set (Option of either having 1 basis set for all, or individual basis set for each atom)
* ECP (Option of either having 1 ECP for all, or individual ECP for each atom)
* [Driver](http://www.nwchem-sw.org/index.php/DRIVER)
* [Hessian](http://www.nwchem-sw.org/index.php/Release66:Hessians_%26_Vibrational_Frequencies)
* Calculation Method ([SCF](http://www.nwchem-sw.org/index.php/Release66:Hartree-Fock_Theory_for_Molecules),[DFT](http://www.nwchem-sw.org/index.php/Release66:Density_Functional_Theory_for_Molecules),[MP2](http://www.nwchem-sw.org/index.php/Release66:MP2),[CISD](http://www.nwchem-sw.org/index.php/Release66:TCE),[CCSD](http://www.nwchem-sw.org/index.php/Release66:TCE),[CCSD(T)](http://www.nwchem-sw.org/index.php/Release66:TCE),[MCSCF](http://www.nwchem-sw.org/index.php/Release66:Multiconfiguration_SCF))

### Additional Information
* Currently, only 0 charge systems
* SCF,DFT,MP2,CISD,CCSD,CCSD(T),MCSCF calculations only
* Optimization, Energy, Frequency calculations only
* The program has very little safety nets, so if you make an mistake, it is advised to restart the program and try again. 

### Compiling Information
Compile normally
***