# Introduction
The Propagation component allows the simulation to create a new generation based off of the fittest parents of the previous generation. Currently, only one method of propagating a new generation is implemented, with more planned for future updates.

# Dependencies
<details>
The Propogation component depends on the following inclusions:
<summary>Click to view dependencies</summary>


* ## iostream
> iostream is required in virtually all components to allow some form of either input or output to the console.

* ## nlohmann/json.hpp
> The much-loved nlohman JSON library is what allows us to create virtually every object within the simulation and is necessary to create the newest individuals and their constituent genes.

* ## fitness.h
> As individuals are created in Propagation and returned from the Mutators, they are passed along to Fitness for evaluation against the target genome.

* ## mutators.h
> Once individuals are created, they are sent through the Mutators component to alter their genome base-by-base at a set frequency as determined in SimSettings. After they are mutated, individuals are passed to the Fitness components for evaluation.

* ## propagation.h
> This is the header file for Propagation and due to standard practice is to be included in its own source file.

* ## simSettings.h
> Propagation, like other components, needs to be able to access SimSettings to get values for various settings.
</details>