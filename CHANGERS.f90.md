The program can change the basis set format between any of the following programs: demon2k, Gaussian, GAMESS(US), NWChem.

There are specific nuances required for the initial input file for the program to work. These nuances are described in the program, but will also be described here.

GAMESS(US)

1. Insert the number of blocks per atom right after each atom's name (on the same line as atom name)

NWChem

1. Insert the number of blocks per atom before each atom's basis set (on the line before atom name)

2. Insert a "#" at the end of each atom's basis set

Gaussian

1. Insert the number of blocks per atom before each atom's basis set (on the line before atom name)

Demon2k

1. No changes need to be made

Currently the atom supported are: Hydrogen (H), Carbon (C), Oxygen (O), Cerium (Ce)

Run the program with the initial basis set as the argument

Ex: ./Changers.x Initialbasis
