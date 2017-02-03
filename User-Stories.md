## Ethan 
         Card:
         - As a player, I want to be able to start a battleship game so that I can play the computer.
         
         Conversation:
         - GSON will be used to convert to/from java objects
         - Need a model for battleships
         - Need a game model
         
         Confirmation:
         - Test to make sure the default model, when converted to JSON, matches the class example
         - Test battleship model initialization (passing start coord, end coord, and length)

## Hunter
         Card:
         - As a player, I want to be able to place ships on the game-board so that I can properly play the game.

         Conversation:
         - Ships can be placed anywhere inside the 10x10 board.
         - Orientation of the ships can be specified.

         Confirmation:
         - Test to make sure the ship wont be out of bounds
         - Test to make sure the ship wont overlap with another ship

## Francisco 
         Card: 
         - As a player, I want the game to reset once someone has hit all their opponents ships so that I can continue playing.

         Conversation:
         - read the length of the hits array to check that all locations are hit
         - will check after each successful hit to end the game as soon as possible

         
         Confirmation:
         - Check that game only ends once all opponent ship locations have being hit
         - check that the game is no longer playable after ending the game


## Will
         Card: 
         - As a player, I want to be able to fire at ships so that I can progress in the game.
         
         Conversation:
         - User specifies a row and column to fire at the opposing player's ships.
         - If the user hits an enemy’s ship, then a red square should be displayed on the board at the fire location. 
         - If the player misses an enemy’s ship, then a red square should be displayed on the board at the fire location. 
         - Have the computer fire at the players board randomly each time the player fires.
 
         Confirmation:
         - Check that the column and row specified by the user should match what is displayed on the board. 
         - Check whether or not the fire location hit a ship and display the corresponding square color on the board. 
         - Check that the computer doesn't fire at the same location multiple times. 
 


