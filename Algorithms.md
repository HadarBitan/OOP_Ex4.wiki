# **The main algorithms we create in the Algorithms class:**
### first_init
   In this function we placed the agent for the first time on the graph, meaning at the begining of the game the agents needs to be placed at an opening position that is the best position for catching a pokemon.
   Our strategy was to go over thhe list of pokemon and check which of the first pokemons(the number of pokemon checked as the number of the agents) haden't been caught yet and place the agent in the position of the pokemon.

### place_agent
   In this function we used to place the agents every iteration after all of the agents catches a pokemon and we needs to update their score and speed.
   The strategy of this function is to go over the agents and check for each agent which pokemon is the best catch for this specific agent considering distance, speed and shortest path to get to the pokemon.

### catch_pokemons
   In this function we go over all the agents after we assigned them a pokemon, and send them to catch this pokemon using multiThread.
