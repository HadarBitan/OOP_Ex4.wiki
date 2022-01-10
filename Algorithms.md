# **The main algorithms we create in the Algorithms class:**
### first_init
   In this function we placed the agent for the first time on the graph, meaning at the begining of the game the agents needs to be placed at an opening position that is the best position for catching a pokemon.
   Our strategy was to go over thhe list of pokemon and check which of the first pokemons(the number of pokemon checked as the number of the agents) haden't been caught yet and place the agent in the position of the pokemon.

### divide_pokemon
   In this function we used to divide the pokemons that haden't been caught to the agents, we go over all the agents and check wich pokemon is closer to the agent and then update this agents' assigned pokemon to a nea pokemon.

### catch_pokemons
   In this function we go over all the agents after we assigned them a pokemon, and send them to catch this pokemon.
