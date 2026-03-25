# Parallel CUDA Sheet Simulator

## URL: https://github.com/michaelmichaeln/Parallel-Sheet-Simulator/wiki

## SUMMARY: The project aims to simulate the physical behavior and realistic rendering of a cloth in non-uniform space using a mass-spring model (or Position-Based Dynamics).

## BACKGROUND: 
We are implementing a physics-based cloth simulation, where the cloth is modeled as a 2D grid of particles connected by springs to represent the structural and bending constraints of a physical sheet. Each particle has mass and thus is influenced by forces such as gravity and air resistance. At each timestep, the system will compute the force on every particle, update velocities and positions and ensure that constraints are being enforced, such as collisions with external objects. 

The most compute-intensive portion of this application will be the per-timestep update loop where all the particles and springs will compute the forces, positions, and factors in external constraints. However, this makes this workload a good candidate for parallelization as workload scales directly with the number of particles and external constraints on the cloth. The biggest challenge for parallelization here is that particles share springs, which will lead to conflicts when multiple threads potentially attempt to update the same particle’s force or position. Similarly, constraint enforcements such as maintaining spring lengths will introduce dependencies between neighboring particles which will require being very careful with synchronization. 

The way we want to use data parallelism is mainly by partitioning the particle grid and distributing each portion to a thread, allowing each thread to compute the forces and positions of a set of particles independently. Some challenges will be figuring out exactly how large to make this particle grid, as there is a tradeoff between the time that a thread spends computing and how long synchronization stalls take up in the overall program run time. The high level pseudocode (for now) is as follows: 


```cpp
for each timestep:
    // 1. External Forces (Embarrassingly Parallel)
    parallel over each particle: 
        compute external forces (gravity, wind)
        apply to particle acceleration

    // 2. Internal Spring Forces (The "Scatter" Challenge)
    // NOTE: To avoid atomic operations, parallelize over SPRINGS instead of particles.
    parallel over each spring:
        compute force based on distance between particle A and B
        accumulate force on A and B (requires atomicAdd in CUDA)

    sync

    // 3. Integration (Update State)
    parallel over each particle:
        compute new velocity and position (e.g., Euler or Verlet integration)

    sync

    // 4. Constraint Enforcement (Position-Based Dynamics)
    // This often requires multiple iterations for stability
    for 1 to N_iterations:
        parallel over each constraint:
            solve distance or collision constraint
        sync
```



## CHALLENGES: 

The main challenge in this project comes from the inherent data dependencies in the cloth simulation. Although the workload is highly parallelizable, there are significant connections between the particles, meaning that updates to one particle affect its neighbors. Thus, we cannot parallelize without introducing race conditions or rendering a cloth that is not accurate to physical laws. Additionally, constraints such as maintaining spring lengths or handling any collisions with external objects that we introduce will require sequential-style updates, which will limit the efficiency of parallelization and additionally require us to be more careful with scheduling and sync strategies. 

For the workload, the dependencies are in the per-timestep computations over the grid of particles. There is some spatial locality, since neighboring particles can be accessed together, but memory access patterns will likely become irregular when we handle collisions and constraints. There is a lot of communication dependency for this problem; although the actual physics calculations are not computationally intensive, they will require frequent reads and writes to some shared particle data structure. This will lead to increased synchronization, which we have to optimize.


### Synchronization
Interdependencies will heavily constrain the workload in our simulation. In a mass-spring model, multiple nodes connect in a mesh that defines the cloth. If we assign threads to compute spring forces, multiple threads will inevitably attempt to write to the same particle's memory address simultaneously. Resolving these race conditions without bottlenecking the simulation will be a large challenge.

### Memory Access and Locality
While there is inherent spatial locality in the cloth grid, achieving optimal memory bandwidth on a GPU requires structuring our data and access patterns carefully to avoid unnecessary cache contention and conflicts.

### Execution Divergence
While the basic physics integration step is relatively uniform, the collision detection phase introduces massive execution divergence. Threads processing particles in free-fall will require very few instructions. This causes severe warp divergence on the GPU, leaving many cores idle while waiting for the complex collision branches to resolve.

## RESOURCES:

We will use C/C++ to implement this simulation, and plan to use OpenMP on multicore CPU machines as well as run on NVIDIA GPUs to compare the results. We want to reference standard graphics and simulation resources, as well as papers on mass-spring cloth systems. Specifically, we plan to reference “Physically Based Modeling: Principles and Practice”, a textbook on mathematical and algorithmic principles for implementing real-world dynamics and visualizing them. Although we haven’t found an applicable starter code yet, we may also look for some amount of starter code that demonstrates how to implement this system in serial code in order to aid with the actual math and physics computations that are involved in our program. We may also use small utility libraries for visualization and linear algebra abilities. 

## GOALS AND DELIVERABLES:

PLAN TO ACHIEVE:
Our primary goal is to build a correct and efficient parallel cloth simulation using a mass-spring model. The primary way that this model will be rendered is a cloth/sheet that is dropped from a height onto a surface, so we want it to demonstrate how the cloth flows in the air and how the cloth reacts when hitting a surface. We want to achieve a good amount of speedup (around 4-8x on 8 cores), and ideally want to be able to render the simulation in close to real time for smaller problem sizes. Additionally, we will do experiments with thread size, problem size, and different problem constraints to see how that affects scaling and memory accessing. 

HOPE TO ACHIEVE:
If we are able, we would like to extend the simulation to include more complex collision handling, wind effects, or more complex surface areas that the cloth is falling on to. This would be the most interesting extension from our “plan to achieve”, but if we are able to get the primary goals done in a timely manner, we would also like to scale the parallelism better to achieve near real-time performance for bigger cloth sizes. 


## PLATFORM CHOICE: 

### HARDWARE: NVIDIA GPUs
A cloth simulation consisting of thousands to millions of interconnected particles possesses massive inherent data parallelism. At every time step, the same physical integration equations must be applied to every single node in the system. An NVIDIA GPU's SIMT architecture would perfectly take advantage of this highly parallel workload via hyperthreading.

### SOFTWARE: CUDA

Explicit Memory Control: As established, this workload is heavily memory-bound due to the need to fetch neighboring particle data to compute spring forces. CUDA provides low-level, explicit control over the GPU's memory hierarchy. It allows me to utilize fast, on-chip Shared Memory to cache particle positions within a thread block, drastically reducing the number of slow Global Memory reads required. It also allows for the precise structuring of data to ensure memory coalescing.

Fine-Grained Synchronization: Overcoming the race conditions inherent in a highly connected mass-spring system requires precise thread coordination. CUDA offers necessary primitives—such as atomic operations, thread block barriers (__syncthreads()), and warp-level shuffle instructions—that are essential for implementing safe, lock-free parallel reductions and scatter/gather routines without crippling performance.

## SCHEDULE:


Week 1 (Mar 25 - Mar 31):
* Finalize project design, basic architecture, and idea for program pseudocode. Set up codebase, github. 
Week 2 (Apr 1 - Apr 7):
* Implement the sequential version of simulation with gravity and simple spring forces, and decide the surface that the cloth should initially fall onto. Create visualization tool for both sequential and parallel versions. 
Week 3 (Apr 8 - Apr 14):
* Identify bottlenecks in the sequential version and record. Implement an initial parallel version, ensure correctness and resolve the major race conditions. Collect the preliminary performance results, plan for other sections of optimization, and prepare the milestone report. 
Week 4 (Apr 15 - Apr 21):
* Refine the parallelization strategy to improve performance (reduce syncs, improve the partitioning, etc.). Expand the performance evaluation across more thread counts and input sizes. Begin drafting the final report sections. 
Week 5 (Apr 22 - Apr 28):
* Complete full experimental evaluation and analyze results (speedup, scalability, bottlenecks). Implement any optional features if time permits. Finalize graphs, complete report writeup. 
Final few days (Apr 29 - Apr 30):
* Submit code + report, finalize the demo and visualization for presentation. 

