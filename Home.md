# Welcome to the fc wiki!
Here are some steps towards doing some Molecular Dynamics.These steps are programmed in fortran subroutines, bash and python scripts.

1. The system to be considered is a spherical particle system.

2. Create a matrix for initial conditions (positions x,y for a square system. Then three-dimensional system). This lattice model is useful for liquids or solids. 
We check the positions of the generated xyz file with jmol. The generated vector for each particle has at least 2 coordinates.

2. Then create a force matrix 
