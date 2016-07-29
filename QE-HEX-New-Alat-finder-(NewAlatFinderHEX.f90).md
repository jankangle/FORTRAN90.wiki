

This program is used to find a new alat for Quantum Espresso calculations.

This only works for units cells that have HEX geometry

This is used when the calculation is set to 'vc-relax' (variable-cell)

This number is used to define celldm(1) = new_alat
This number is used to define celldm(3) = c/a


This program finds the alat and the new cell parameters in the output file and calculates the new alat

Run this program with the argument with the output file.

Ex: ./Alatfinder.x opt.out
