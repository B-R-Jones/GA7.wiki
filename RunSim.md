## Introduction
RunSim (or SimPkg) is where the simulation itself is ran and controlled from. It is responsible for creating the initial population and determining the fitness of parents to be used for propagation, which is also executed here. It ultimately outputs the entire simulation JSON package.

## Dependencies
The RunSim component requires the following dependencies:
<details>
<summary>Click to view dependencies</summary>

### iostream
> iostream is required in virtually all components to allow some form of either input or output to the console.

### iomanip
> (tbe)

### fstream
> (tbe)

### nlohmann/json.hpp
> The nlohman JSON library is what allows the creation of virtually every object within the simulation and is necessary to create the newest individuals and their constituent genes.

### constructors
> Constructors are used to build each component of the simulation, from individual genes base-by-base to entire populations of individuals.

### fitness
> As individuals are created in Propagation and returned from the Mutators, they are passed along to Fitness for evaluation against the target genome.

### mutators
> Once individuals are created, they are sent through the Mutators component to alter their genome base-by-base at a set frequency as determined in SimSettings. After they are mutated, individuals are passed to the Fitness components for evaluation.

### propagation
> The Propagation component is what dictates how generations are created, using a variety of propagation methods

### simSettings
> RunSim, like other components, needs to be able to access SimSettings to get values for various settings.

</details>

## Functions

<details>

<summary>Click to view functions</summary>

### simPkg

tbe

</details>