#1 (Ethan) - As a developer, I want to be able to exchange the game model using JSON so that a browser-server communication scheme can be used.

         - GSON will be used to converte to/from java objects

#2 (Hunter) - As a user, I want to be able to place ships on the game-board so that I can properly play the game

         - Ships can be placed anywhere inside the 10x10 board
         - Orientation of the ships can be specified

#3 (Francisco) - As a player, I want the computer's ships locations to be randomized so that each game is unique.
     
         conversation:
         - location coordinate of each ship will be randomized
         - orientation of ships will be randomized
         
         confirmation:
         - check that all placements are legal on the board
         - check that none of the ships overlap

