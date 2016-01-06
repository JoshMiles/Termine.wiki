# Sprites

Now you've got your game setup, it's time to think about the Player. But before we can even think about programming in the Player, we have to design it. Termine uses a text-file based system for both Sprites and Maps. You can use Visual Studio as your editor, so no need for any more tools.
Simply create a text file, as shown, and design the player.

> ![](http://i.imgur.com/T2mo1Zn.gif)

Once you've designed your player (I'd recommend simply a 3x3 character made of '#' symbols), save the text file.

**IMPORTANT! Ensure you change the property '_Copy To Output Directory_' to '_Copy Always_'.**

> ![](http://i.imgur.com/gIXLhPK.gif)

# Players

We can now create the Sprite object which we will give to the Player. We will do this using a pre-built Sprite loading function.

Code: `Player player = new Player(SpriteLoader.LoadSpriteFromFile(BaseDirectory + "Player.txt"));`

Where "Player.txt" is the name of your player's Sprite file.

> ([Download Player.txt example here](http://pastebin.com/mpGqTdiQ))

# Maps

The game is useless without a map, and you design the map in the same way you design the player. 
I named my map file 'Map.txt', you can download it from [here](http://pastebin.com/tvmVjW2t).

**IMPORTANT! Ensure you change the property '_Copy To Output Directory_' to '_Copy Always_'.**

It is now time to program the map into the game, how exciting.

> ![](http://i.imgur.com/vsJnSop.gif)

You must first create a new object of Map by using `Map main = new Map();` and then you must define the map sprite using a similar Sprite loader as the Player's.

`Map main = new Map(MapLoader.LoadMapFromFile(BaseDirectory + "Map.txt"));`

You can now assign the Player you made earlier to the map by using:

`main.Player = player;`

# Test It Out!

We've just got to add one more line of code. `Run(main);`

> ![](http://i.imgur.com/cURAFVQ.gif)

And whola! You're game should run! Use the WASD keys to move. You'll notice there is currently no collision, we'll add that in the next tutorial!

> ![](http://i.imgur.com/SQRQeDC.gif)