This is where you will find the necessary information on the following programs Search the subroutine code (ie S1) to skip to that section or click the link.

1. [Read_Input (S1)](https://github.com/jankangle/FORTRAN90/wiki/Subroutines#read_inputs1)
2. [PrintMatrixScreen (S2)](https://github.com/jankangle/FORTRAN90/wiki/Subroutines#printmatrixscreen-s2)
3. [Matsize (S3)](https://github.com/jankangle/FORTRAN90/wiki/Subroutines#matsize-s3)
4. [Filesize (S4)](https://github.com/jankangle/FORTRAN90/wiki/Subroutines#filesize-s4)
5. [CreateIdent (S5)](https://github.com/jankangle/FORTRAN90/wiki/Subroutines#createident-s5)

***
## [Read_Input(S1)](https://github.com/jankangle/FORTRAN90/blob/master/Subroutines/Read_input.f90)

### Purpose
Allows the use of arguments when running a program `Ex. ./prog.x arg1 arg2 arg3`

### Additional Information
Must define finp in the module, so it can be used in other subroutines

***
## [PrintMatrixScreen (S2)](https://github.com/jankangle/FORTRAN90/blob/master/Subroutines/PrintMatrixScreen.f90)

### Purpose
Prints the matrix on the screen

### Additional Information
Works better with square matrices

***
## [Matsize (S3)](https://github.com/jankangle/FORTRAN90/blob/master/Subroutines/Matsize.f90)

### Purpose
Ask for the size of the matrix

### Additional Information
Nothing
***
## [Filesize (S4)](https://github.com/jankangle/FORTRAN90/blob/master/Subroutines/Filesize.f90)

### Purpose
Finds out the number of lines in the file

### Additional Information
finp must be defined
***
## [CreateIdent (S5)](https://github.com/jankangle/FORTRAN90/blob/master/Subroutines/CreateIdent.f90)

### Purpose
Creates a nxn identity matrix where n is defined by the intent(in)

### Additional Information
n is defined by the intent(in)
***