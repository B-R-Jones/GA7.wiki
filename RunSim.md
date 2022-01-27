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

<summary>Click to view component functions</summary>

### simPkg

<details>

<summary>Click to view function</summary>

**RunSim** begins by instantiating the empty _simPkg_ and _pop_ JSON objects. Run sim then instantiates and increments an integer counter _i_ from 0 to the value returned by **getGenerationCount** from the SimSettings component. For each iteration of this loop, a new empty _generation_ JSON object is created. The generation is given an ID equivalent to the current value of _i_, and then passed to an `if/else` that looks at the value of _i_ to determine if it is equivalent to 0 or not. 

If the value of _i_ is equal to 0, the current _pop_ object is set via the results of **constructPopulation** within the Constructors component. If the value of _i_ is greater than 0, the `else` portion is triggered instead. This instantiates two empty JSON objects _parentA_ and _parentB_ which are then passed through **findFittest** within the Fitness component to determine the top two fittest individuals of that population. Once these individuals are found, they are passed to **propagateGeneration** and used to set the value of the _pop_ object.

After the _pop_ object is set, it is passed to **processPopulationMutations** where each individual's genes are mutated at a fixed rate found in SimSettings. RunSim then passes the current empty _generation_ and now filled _pop_ objects to **runGenCycles**, where accumulation values for the appropriate genes are determined. Once this is complete, the now filled _generation_ object is sent to a local file location using a _genFeed_ string variable. The _generation_ object is then appended to the _simPkg_ object.

After the _i_ counter variable reaches the value returned by **getGenerationSize**, the entire _simPkg_ JSON object is returned to **main**.

```c++
nlohmann::json simPkg()
{
	nlohmann::json simPkg;
	nlohmann::json pop;
	for (int i = 0; i < getGenerationCount(); ++i)
	{
		std::cout << "Processing generation " << std::to_string(i) << "..." << std::endl;
		nlohmann::json generation;
		generation["id"] = i;
		if (i == 0)
		{
			pop = constructPopulationJson();
		}
		else
		{
			nlohmann::json parentA;
			nlohmann::json parentB;
			findFittest(pop, parentA, parentB);
			pop = propagateGeneration(parentA, parentB);
			processPopulationMutations(pop);
		};
		runGenCycles(generation, pop);
		std::ofstream genFeed("C:/Users/brent/source/repos/GA7/testing/json/sim/simGen" + std::to_string(i) + ".json");
		genFeed << std::setw(4) << generation << std::endl;
		simPkg["generations"].push_back(generation);
	}
	return simPkg;
}

```

</details>