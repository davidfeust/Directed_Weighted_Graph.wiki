# overview on the game in our code
The "game" itself is an automated game, in the game you can choose scenario 
and the server will upload your grade to his database. 
Each scenario contains a directed weighted graph.
In the beginning of each scenario the server choose how many agents will participate in the game.
In our game we representing the agents as Pikachu from the Pokémon series.
In order to get as much points (grade) as you can the agents have to eat as much fruits as they can,
every time that one of the fruits has been eaten a new fruit appear randomly by the server.\
To understand more about our strategy for the game you can read this page:

https://github.com/davidfeust/Directed_Weighted_Graph/wiki/The-Pokemons-Game
![s2](https://user-images.githubusercontent.com/73063199/102026385-32bc5180-3da6-11eb-9925-5a2cdf6150cf.jpg)
The different color of the fruit symbolize their value, red - high value ,orange - low value, blue - for fruit with -1 type (you can read more about it in the code).