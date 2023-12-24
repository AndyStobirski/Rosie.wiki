Welcome to the Rosie wiki!

Rosie is a little dog who just wants to get home and the quickest way to do it is through a vile dungeon!

# Top Level

* Game1.cs - MonoGame's main class, contains code for keyhandling and drawing, implements the following classes:
* RosieGame.cs - the game's overall container, declared in the above class,
* InputHandler.cs - handles keypresses, feeds back to the user with prompts and messages, when a key sequence is recognised, it issues a command to RosieGame.cs

## RosieGame.cs

This class contains: 
* a list of levels, 
* messages list,
* player messaging,
* player data,
* command handling,
