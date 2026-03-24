# Parallel CUDA Sheet Simulator

## URL: https://github.com/michaelmichaeln/Parallel-Sheet-Simulator/wiki

## SUMMARY: The project aims to simulate the physical behavior and realistic rendering of a cloth in non-uniform space using a mass-spring model (or Position-Based Dynamics).

## BACKGROUND: 
The simulation of a cloth will require the calculation of physical forces and positional updates of up to millions of interconnected particles on our cloth. Additionally, our cloth simulation will take place on irregular spaces and surfaces, meaning that we will also have to have robust collision detection. Simulation accounting for both collision and cloth dynamics at higher frame rates will require that our calculations be done incredibly quickly and precisely to create accurate cloth simulations. 


## CHALLENGES: 


### Synchronization
Interdependencies will heavily constrain the workload in our simulation. In a mass-spring model, multiple nodes connect in a mesh that defines the cloth. If we assign threads to compute spring forces, multiple threads will inevitably attempt to write to the same particle's memory address simultaneously. Resolving these race conditions without bottlenecking the simulation will be a large challenge.

### Memory Access and Locality
While there is inherent spatial locality in the cloth grid, achieving optimal memory bandwidth on a GPU requires structuring our data and access patterns carefully to avoid unnecessary cache contention and conflicts.

### Execution Divergence
While the basic physics integration step is relatively uniform, the collision detection phase introduces massive execution divergence. Threads processing particles in free-fall will require very few instructions. This causes severe warp divergence on the GPU, leaving many cores idle while waiting for the complex collision branches to resolve.

## RESOURCES:

## GOALS AND DELIVERABLES:

## PLATFORM CHOICE: 

### HARDWARE: NVIDIA GPUs
A cloth simulation consisting of thousands to millions of interconnected particles possesses massive inherent data parallelism. At every time step, the same physical integration equations must be applied to every single node in the system. An NVIDIA GPU's SIMT architecture would perfectly take advantage of this highly parallel workload via hyperthreading.

### SOFTWARE: CUDA

Explicit Memory Control: As established, this workload is heavily memory-bound due to the need to fetch neighboring particle data to compute spring forces. CUDA provides low-level, explicit control over the GPU's memory hierarchy. It allows me to utilize fast, on-chip Shared Memory to cache particle positions within a thread block, drastically reducing the number of slow Global Memory reads required. It also allows for the precise structuring of data to ensure memory coalescing.

Fine-Grained Synchronization: Overcoming the race conditions inherent in a highly connected mass-spring system requires precise thread coordination. CUDA offers necessary primitives—such as atomic operations, thread block barriers (__syncthreads()), and warp-level shuffle instructions—that are essential for implementing safe, lock-free parallel reductions and scatter/gather routines without crippling performance.

## SCHEDULE:
