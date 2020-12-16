
## The purpose of the game
In the Pokemon game the agents (Pokemon) must eat as much fruit as possible at the given time. The game board is a weighted and directed graph, and the agents can only move on the edges of the graph. When an agent passes through an edge in which there is fruit, he eats it, and the value of the fruit is added to the total score at that level. The speed of the agent is determined by the amount of fruit he ate - the more he ate his speed will increase.
There are several possible scenarios game. In each scenario the parameters of the game change, such as the graph, the number of agents, the number of fruits at any given moment and more.

## The progress of the game
The conduct of the game is automatic. The game scenario and its data come from a server. In this project the client side is written. The client should take care of placing the Pokemon at the beginning of the game, and writing algorithms that will manage the movement of the agents at any given moment so that they can eat as much fruit as possible.

## Our project
Our project is consists of several parts (everything in 'gameClient' package):
- Game management - the main class that run the game:
    - Ex2
    - Runner
    - Algo
    - Controller
- Data management - Manage and save the data coming from the server, in addition to other data used during the game:
    - Arena
    - Agent
    - Pokemon
- Graphical User Interface:
    - GameGUI
    - GameViwe
    - GameViwePlus
    - Panel

## Game strategy
Our game strategy, managed in the Algo and Runner class is as follows:
1. *Start:*
At the beginning of the game an algorithm will check all the given fruits, and will choose to place the agents next to the fruits with the highest values. If there are more fruit then agents, the algorithm will scatter the agents at distances from each other so that the agents go in different directions.

>Executing functions: \
``
static void placeAgents(int num_of_agents, game_service game)
`` \
``
static void placeAgentsByDist(int num_of_agents, game_service game)
`` 

2. *Creating a path:*
At each stage of the game we define for each agent a destantion node which he goes in a predetermined path. The destantion of each agent is determined by weighting the fruit with the shortest path (given the directed weighted graph, using Dijkstra's algorithm from WDGraph_Algo class), with the fruit having the highest value. Once the agent gains speed, through fruit eating, the algorithm will always select only the shortest path, regardless of the value of the fruit.
In addition, the algorithm will not let the agent go to the fruit that there is already another agent on the way to.
>Executing functions: \
``
synchronized static void createPath(Agent a)
`` \
``
synchronized static void createPathByValDist(Agent a)
`` \
``
synchronized static void createPathByDistance(Agent a)
`` 
3. *Choose next step:*
Because the server allows each agent to select one step ahead at the time, the next step is selected simply according to the path defined for that agent. In addition, if another agent has already eaten the fruit to which the agent is going, a new path will be created for that agent.
>Executing functions: \
``
 static int nextMove(game_service game, Agent a)
`` 


4. *Moves*:
One of the goals of the game is to call the *move()* method in the server as little as possible. For this purpose, within the main loop of the game the Thread is asked to sleep for the time that the agent is progressing towards the next nearest destination set for him. Of course, if there are several agents, the Thread will sleep the minimum time required after weighing all the agents.
For this purpose, a calculation is made of the speed and the way (in addition to the weight of the edge) in order to know how much time there is to sleep, until the next call to *move()*.
>Executing functions: \
``
In Algo: synchronized static long toSleep(Agent a, int next_dest) 
`` \
``
In Runner & Inner class Mover: public void run()
`` 

## Average result
| Level 	| Averag Grade 	| Averag  Moves 	|
|-------	|--------------	|---------------	|
| 0     	| 144.67       	| 96.67         	|
| 1     	| 481.67       	| 320.33        	|
| 2     	| 195.67       	| 115.33        	|
| 3     	| 746.67       	| 363.00        	|
| 4     	| 296.67       	| 149.67        	|
| 5     	| 663.33       	| 343.00        	|
| 6     	| 79.00        	| 71.67         	|
| 7     	| 341.00       	| 280.00        	|
| 8     	| 83.67        	| 88.33         	|
| 9     	| 366.00       	| 278.33        	|
| 10    	| 95.67        	| 95.67         	|
| 11    	| 1563.33      	| 602.33        	|
| 12    	| 61.33        	| 74.33         	|
| 13    	| 251.33       	| 484.00        	|
| 14    	| 142.33       	| 264.33        	|
| 15    	| 276.33       	| 238.67        	|
| 16    	| 224.33       	| 265.00        	|
| 17    	| 912.33       	| 587.67        	|
| 18    	| 40.00        	| 72.33         	|
| 19    	| 276.00       	| 494.00        	|
| 20    	| 110.00       	| 250.67        	|
| 21    	| 256.67       	| 237.00        	|
| 22    	| 135.00       	| 239.00        	|
| 23    	| 797.67       	| 573.00        	|