This represent the main calculate of the Game Data, the lower the number of calls - the higher the score.

## The Fanction Methods

* ### init(Agent thread, CL_Agent agent)
The central method of move data.
       moves the agents, check for congestions
       and check if an agent is stuck or without nodes.

* ### checkOnClock(int nextNode)
Calculate the sleeping time of the agents according to their targets.

* ### moveAgents()
Communicate with the server to move and get
      current position of elements on the graph.

* ### nextNode(int src)
Calculate the path of the agent.

* ### checkPokemon(List<CL_Pokemon> pokes, int src)
Finds the closet pokemon with the highest value and reserve it.

* ### findNextPokemon(List<CL_Pokemon> pokes, int src)
Reserve another target for the agent closest
       to it's current target.

