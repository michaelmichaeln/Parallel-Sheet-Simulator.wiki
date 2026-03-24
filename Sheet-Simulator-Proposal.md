# Parallel CUDA Sheet Simulator

## URL: https://github.com/michaelmichaeln/Parallel-Sheet-Simulator/wiki

## SUMMARY: The project aims to simulate the physical behavior and realistic rendering of a cloth in non-uniform space using a mass-spring model (or Position-Based Dynamics).

## BACKGROUND: 
The simulation of a cloth will require the calculation of physical forces and positional updates of up to millions of interconnected particles on our cloth. Additionally, our cloth simulation will take place on irregular spaces and surfaces, meaning that we will also have to have robust collision detection. Simulation accounting for both collision and cloth dynamics at higher frame rates will require that our calculations be done incredibly quickly and precisely to create accurate cloth simulations. 

Workload Characteristics:Dependencies and Synchronization: The workload is heavily constrained by dependencies. In a mass-spring model, multiple springs connect to a single particle. If we assign threads to compute spring forces, multiple threads will inevitably attempt to write to the same particle's memory address simultaneously. Resolving these race conditions without bottlenecking the simulation—either through atomic operations, scatter/gather techniques, or graph coloring (red-black compute)—is a major challenge.Memory Access and Locality: Cloth simulation is notoriously memory-bound, meaning it has a high communication-to-computation ratio. The actual math to calculate a spring force is cheap, but fetching the positions and velocities of neighboring particles is expensive. While there is inherent spatial locality in the cloth grid, achieving optimal memory bandwidth on a GPU requires structuring our data carefully (using Structure of Arrays rather than Array of Structures) to ensure consecutive threads read consecutive blocks of memory (memory coalescing).Divergent Execution: While the basic physics integration step is relatively uniform, the collision detection phase introduces massive execution divergence. Threads processing particles in free-fall will require very few instructions. Conversely, threads processing particles that are colliding with irregular surfaces—or undergoing $O(n^2)$ self-collision checks—will branch into complex, computationally heavy logic. This causes severe warp divergence on the GPU, leaving many cores idle while waiting for the complex collision branches to resolve.

## CHALLENGES: 
### Synchronization


## RESOURCES:

## GOALS AND DELIVERABLES:

## PLATFORM CHOICE: CUDA

## SCHEDULE:
