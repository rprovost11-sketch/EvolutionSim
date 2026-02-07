# EvolutionSim
A simple evolution simulation.

To run the package

   python3 EvolutionSim.py

This simulation is a closed world.  The rules of the world:

- The blue blocks are animals.
- Each block is a separate animal.
- The green blocks are plant.
- All blocks are one plant.
- The conservation of energy holds for this wold.
- Each plant cell has 10 units of energy.
- Each animal cell has a varrying amount of energy.
- A simultation's time is measured in ticks.  A 'tick' is the basic unit of time.
- At each tick, each entity in the simulation advances one tick (one unit of time).
- At each tick, the plant absorbs any free energy to grow more cells.
- At each tick, the animal cells have one of several things it can do:
     move, feed, reproduce, die.
- An animal can sense its neighbours.
- An animal next to a plant cell may eat the cell to obtain its energy.
- An animal cell can't reproduce until it reaches the age of maturity.
- When an animal begins it has a movement dna.
- When an animal reproduces, its daughters may experience 1 mutation in the dna.
- When an animal dies its remaining energy becomes 'free' in the world.
- An animal's dna dicates a repeating sequence of movements.
