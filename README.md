## Small kernel batching in Quantum ESPRESSO

The Quantum ESPRESSO is a code applied for solving the Kohn-Sham eigenvalue problem with the use of a plane-wave basis approach. It is based on the DFT (Density Functional Theory) with also the add of pseudopotential approximations.
The eigenvalue problem is solved with the Davidson diagonalization method.

The current folder contains the resources necessary for the cbToy mini-app extracted from Quantum Espresso and provided with the changes implemented for the MHPC Thesis.
The work consists in the implementation of batching techniques for educing the number of kernel launches.

The main program is the following: cbToy/cb_davidson_main.f90.
The Davidson diagonalization, extracted from the Quantum ESPRESSO code, is: KS_Solvers/Davidson/cegterg.f90.

The qeToy mini-app is characterized by a Hamiltonian similar to the one used for the whole Quantum ESPRESSO and it is a mini-app used to test the changes for configurations closer to real Quantum ESPRESSO applications.


### Input parameters
The parameters in input for the code are contained in the files provided in the directory examples. 
In input the following parameters are given :
- Crystal system
- david : maximum subspace matrix dimension within the Davidson iterative method
- ncell : used to extend the cell along the three space directions
- ecutwfc : energy cutoff for the crystal system atom
- ethr : threshold for the convergence of the iterative Davidson method
- nk_batches : number of k-points per group/slot
- total number of k-points

The number of eigenvalues for the reduced matrix in the iterative method is set to 64.



### CUDA version APIs
The NVIDIA API used for the diagonalization of the reduced matrices (cuSolverDnXsyevBatched) is available for a CUDA version from the 12.6. This means that if the hardware is provided with drivers with an older CUDA version, another API must be used (cuSolverZheevjBatched). 




### Branches

The branches were created for certain milestones in the development:
- first_diag_single_batched_call : batching of matrix multiplication (cuBLAS), diagonalization (cuSOLVER) and FFT (cuFFT) with the FFT batched only across the k-points;
- single-thread-cegterg : optimization and synchronization fixes and conversion from multi-thread (1 thread per k-point) to single-thread (1 thread per k-point group) structure;
- stage-b-merged : optimization of the single-thread code version in the Davidson diagonalization subroutine (cegterg.f90). 
