Overview
========

The Allocation model is responsible for taking a
[Region](Region) full of [Cell](Cell)s, and a set of [PotentialAgent](PotentialAgent)s, and re-allocating land to new agents. This can include mechanisms such as:

-   replacing agents who have given up
-   allowing new agents to force out existing ones
-   some form of market
-   top down optimisation
-   etc.

The idea is to use the [Competitiveness](Competitiveness) of [Agent](Agent)s and [PotentialAgent](PotentialAgent)s based on the supply, demand and ability to produce in the [Region](Region)/[Cell](Cell).

Note that allocation does not take place during the initial time step. The main reason is to allow CRAFTY to synchronise demand, calculate and
synchronise supply, and determine competitiveness (which take place after allocation in the time step cycle). This leads to the assumption
that initial land use patterns represent those of the initial time step.

Implementations  
===============

Current implementations are:

-   [SimpleAllocationModel](SimpleAllocationModel): this looks for any empty cells, and puts the most competitive potential agent into each one in a random order
-   [GiveUpGiveInAllocationModel](GiveUpGiveInAllocationModel):
    in addition to the Simple model, this randomly samples potential agents based on their general competitiveness in the region(Region), and allows them to try to take over a number of cells.
-   [BestProductionFirstGiveUpGiveInAllocationModel](BestProductionFirstGiveUpGiveInAllocationModel):
    Cells that sampled potential agents seek to take over are selected based on the potential agents\' potential production of its main service on the particular cell.
-   [InitiallyRandomAllocationModel](InitiallyRandomAllocationModel): Allocates AFTs randomly, possibly based on set proportions of AFTs, during the time step after the initial step.

Caveats 
=======
 
