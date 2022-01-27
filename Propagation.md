# Introduction
The Propagation component allows the simulation to create a new generation based off of the fittest parents of the previous generation. Currently, only one method of propagating a new generation is implemented, with more planned for future updates.

# Dependencies
<details>
The Propogation component depends on the following inclusions:
<summary>Click to view dependencies</summary>

* ### iostream
> iostream is required in virtually all components to allow some form of either input or output to the console.

* ### nlohmann/json.hpp
> The nlohman JSON library is what allows us to create virtually every object within the simulation and is necessary to create the newest individuals and their constituent genes.

* ### fitness.h
> As individuals are created in Propagation and returned from the Mutators, they are passed along to Fitness for evaluation against the target genome.

* ### mutators.h
> Once individuals are created, they are sent through the Mutators component to alter their genome base-by-base at a set frequency as determined in SimSettings. After they are mutated, individuals are passed to the Fitness components for evaluation.

* ### propagation.h
> This is the header file for Propagation and due to standard practice is to be included in its own source file.

* ### simSettings.h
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

**propagateGeneration** requires parentA and parentB to be passed as JSON objects and also requires an integer to determine which propagation method to use. Currently, only one propagation method is active. The function instantiates a new JSON object _pop_ which is set using the parents passed to **propagateGeneration**. The _pop_ object is then returned to the calling method as a new generation.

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

**propGenM0** instantiates a new _pop_ object and increments an _indCount_ variable through a loop from 0 to the value returned by calling **getGenerationSize** in the SimSettings component. During each loop, a new _ind_ JSON object is created to hold the new individual and is given an ID equal to the current value of _indCount_. Next, another loop is run that increments a _chromCount_ variable from 0 to the value given by **getChromosomeCount**, also held in SimSettings. For each loop, the value of _chromCount_ is checked; if it is equal to 0, we assign the first chromosome of our new individual as the first chromosome of parentA - otherwise, if our chromCount is above 0, we set the second chromosome of parentB as our new individual's own second chromosome. This looping process ends in an individual that is a true diploid.

Once our new _ind_ is created, we pass it to **mutate** (a piece of the Mutators component) where its bases are altered at a set frequency, and finally to **fitnessEval**, where a final fitness score is assigned to the individual. Once the new individual is finished being evaluated, it is added to the _pop_ object and the process is repeated until the generation size matches that found in **getGenerationSize**. Once this has been achieved the _pop_ object is returned to the calling method.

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

