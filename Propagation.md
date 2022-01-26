# Introduction
The Propagation component allows the simulation to create a new generation based off of the fittest parents of the previous generation. Currently, only one method of propagating a new generation is implemented, with more planned for future updates.

# Dependencies
<details>
The Propogation component depends on the following inclusions:
<summary>Click to view dependencies</summary>

* ## iostream
> iostream is required in virtually all components to allow some form of either input or output to the console.

* ## nlohmann/json.hpp
> The nlohman JSON library is what allows us to create virtually every object within the simulation and is necessary to create the newest individuals and their constituent genes.

* ## fitness.h
> As individuals are created in Propagation and returned from the Mutators, they are passed along to Fitness for evaluation against the target genome.

* ## mutators.h
> Once individuals are created, they are sent through the Mutators component to alter their genome base-by-base at a set frequency as determined in SimSettings. After they are mutated, individuals are passed to the Fitness components for evaluation.

* ## propagation.h
> This is the header file for Propagation and due to standard practice is to be included in its own source file.

* ## simSettings.h
> Propagation, like other components, needs to be able to access SimSettings to get values for various settings.
</details>

# Functions
<details>
There are two main functions currently implemented in the Propagation component:
<summary>Click to view component functions</summary>

## propagateGeneration()
<details>
<summary>Click to view function</summary>

Required parameters:
* > nlohmann::json parentA
* > nlohmann::json parentB
* > int choice

**propagateGeneration** requires parentA and parentB to be passed as JSON objects and also requires an integer to determine which propagation method to use. Currently, only one propagation method is active. The function instantiates a new JSON object _pop_ which is set using the parents passed to **propagateGeneration**. The _pop_ object is then returned to the calling function as a new generation.

```c++
nlohmann::json propagateGeneration(nlohmann::json parentA, nlohmann::json parentB, int choice)
{
	nlohmann::json pop;
	switch(choice)
	{
	case 0: pop = propGenM0(parentA, parentB);
		break;
	}
	return pop;
}
```
</details>

## propGenM0()
<details>
<summary>Click to view function</summary>

Required parameters:
* > nlohmann::json parentA
* > nlohmann::json parentB

**propGenM0** requires both parentA and parentB to be set before being passed; propGenM0 should only be called from **propagateGeneration** if the parents have already been set; otherwise, both need to be set through some function of the Fitness component.

```c++
nlohmann::json propGenM0(nlohmann::json parentA, nlohmann::json parentB)
{
	nlohmann::json pop;
	for (int indCount = 0; indCount < getGenerationSize(); ++indCount)
	{
		nlohmann::json ind;
		ind["id"] = indCount;
		for (int chromCount = 0; chromCount < getChromosomeCount(); ++chromCount)
		{
			if (chromCount == 0)
			{
				ind["chromosomes"].push_back(parentA["chromosomes"].at(chromCount));
			}
			else
			{
				ind["chromosomes"].push_back(parentB["chromosomes"].at(chromCount));
			}
		}
		mutate(ind);
		fitnessEval(ind);
		pop["individuals"].push_back(ind);
	}
	return pop;
}
```

</details>

</details>

