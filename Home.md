# Welcome to the OOP_Ex4 wiki!
## Welcome to our fourth OOP project
## Overview:
Writing an algorithms for a pokemon game.    
In this project we got an online server for a pokemon game, in the game we have the agents and the pokemon,
our task was to create an algorithm to catch as many pokemons as possible  with as last moves as possible, the pokemons and agents move on a directed weigthed graph.
> > our idea was to go over all the agents and assign for each one of them a pokemon to catch, each agent represent a thread and has a function run which chose the next node for this agent as the dest node of the edge his pokemon is lying on.
this 2 function 1. place agents and 2. catch pokemons are hapening as lomg as the game is runing and each iteration we load the pokemos and the agents all over again becuase the data of every agent is changing every time he catches a pokemon.
each iteration we also draw the agents un their new places and the new pokemons.
the code didn't continued to the while client is runing loop as we suspect, but this was the general idea.

In the project we use a few data structures that helped the overall task: 
1. a directed weighted graph(we used the algorithm froom our third task)
2. an agent
3. an pokemon

beside those main classes we have a few more calsses that we used such as:
* the main class that start the game 
* an algorithms class including most of the function that got used to run the game
* a GUI directory using pygame to draw the graph, agents, pokemon etc.

> The directory of the directed weighted graph contains:

| Class      | Description |
| :------------| :------------|
| NodeData  | represents a vertices on the grap |
| Point3D      |    represents a 3 coordinates point|
| DiGraph      |    represents an graph based on the vertices and edges |
| GraphAlgo      |    a data structure based on the DirectedWeightedGraph structrue that offers variuos algorithms | 

> The directory of the GUI contains:

| Class      | Description |
| :------------| :------------|
| game_frame  | responsible to draw all the main object on the pygame window |
| ui_elements      |    contain a button element to be used in the main class of the GUI|

> The src directory containing the directories above and the rest of the class:

| Class      | Description |
| :------------| :------------|
| Agent  | represents an agent, implements thread |
| algorithms      |    represents all the algorithms |
| load      |    represents 2 functions to load the agents and the pokemon |
| Pokemon      |    represents an pokemon | 
| main      |    responsible to execute the game using all the algorithms and classes | 

