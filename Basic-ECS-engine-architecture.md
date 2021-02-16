This page outlines the basic design of this ECS and future plans for improvements. If you're not familiar with an ECS, go read [this](https://www.gamedev.net/tutorials/_/technical/game-programming/understanding-component-entity-systems-r3013/).

# Good reads

Currently we're using a rudimentary bitset implementation as outlined by [ECS Back and Forth Part 1](https://skypjack.github.io/2019-02-14-ecs-baf-part-1/). The second part suggests archetypes and sparse sets. Archetypes seems like the way to go for us. 

Another interesting read is Flecs' [Building an ECS](https://ajmmertens.medium.com/building-an-ecs-1-types-hierarchies-and-prefabs-9f07666a1e9d) series. They suggest interesting solutions for parent child relationships and also use archetypes.

# Quick description

### Bitsets
- Have a map of component type to list of components of that type.
- Each entity is an index for each list.
- Have bitsets to accompany each component array that define whether or not something a component is present
- When looking for a family of components, do AND or ANDNOT operations on the bitsets to get a list of entities with matching components.

### Archetypes
Split these huge arrays with empty spaces into archetypes which only contain entities that all share the same exact component types. Now you only need to check that an archetype matches all the requested components!

# Current unique features with bitsets
Bitsets allow us to have some interesting behaviour that we should consider before switching to something else.

### Disabling components
By marking a bit as off but not removing the component within the component array, we can easily enable/disable components without actually removing them. This can further be extended into conditional components, where we can use a system to manage turning components on and off based on certain conditions.
