# The Pokemons Game
## The purpose of the game
In the Pokemon game the agents (Pokemon) must eat as much fruit as possible at the given time. The game board is a weighted and directed graph, and the agents can only move on the edges of the graph. When an agent passes through an edge in which there is fruit, he eats it, and the value of the fruit is added to the total score at that level. The speed of the agent is determined by the amount of fruit he ate - the more he ate the greater his speed.
There are several possible scenarios game. In each scenario the parameters of the game change, such as the graph, the number of agents, the number of fruits at any given moment and more.

## The progress of the game
The conduct of the game is automatic. The game scenario and its data come from a server. In this project the client side is written. The client should take care of placing the Pokemon at the beginning of the game, and writing algorithms that will manage the movement of the agents at any given moment so that they can eat as much fruit as possible.

## Our project
Our project is made up of several parts:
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

