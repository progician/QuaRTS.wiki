QuaRTS
======

It is a RealTime Strategy game that aims, inspired by Blizzard's Starcraft series. However, unlike it's spiritual predecessor, this game aims to be an abstract game, more like chess, which doesn't have background story, characters. The purpose of the game to provide an open platform for real time strategy game enthusiast, both players and designers in order to provide a more timeless experience for the RTS genre.


Vision
------

The game follows these ideals:

* Open
* Accessible
* Competitive
* Abstract/timeless


### Open

The game is open to players, game designers and developers. Players must be able to play on their own free of charge. Designers are welcome to contribute to the rule sets of the game, constantly improving its appeal and fairness. The source code is in the open for developers to inspect, modify, and contribute.

All decisions regarding the game are declared and discussed openly.


### Accessible

All aspects of the game are available for the greater public. Each and every aspects of the game therefore must be representable in the most accessible form, for the maximum reach. From interface of the game, through the external tools that helps to explore the details of past games, to the communication platforms with the developers, designers and other players must be clear, designed to be user-centric.


### Competitive

The game is intended for competitive use. It is meant to have a global reach where players can measure their skills against each other. The game must provide ways to connect these players and keep track of their achievements. It has to keep the rules fair, so players can be compete on a level field. Encourage offline or online events for competition.


### Abstract/timeless

The game is intended to inspire strategical thinking first and foremost. It has to be as abstract as chess to provide a gaming experience without any distraction. It is to be timeless to maintain its appeal throughout the ages. It is not a game based on a story line, it is a game focused on its rules and internal dynamics.


The Basics
----------

At the heart the game is a simulation system in which Units, with specific abilities are following their pre-set course. A simulation from spawning the Players until the the last Player remains called a Match. Each Player have a set of Units which can evolve over the course of the Match through spawning new units or the annihilation of units. Players can manipulate their units through their abilities, and thus set a course of the Match.

A specific class of Units are the Buildings: Any Player left without a Building is forced out of the game. Winner of a Match is the Player left in the Match alone.

Players have two ways to leave a Match, before the Result is declared:
1. Purposefully resign
2. Forced out by the Game

There might be cases where no player can be forced out in a game, in these cases the Result is a Draw. Draw conditions are difficult to foresee at this point.


The Game have the following rules to force out a Player:
* If the Player has lost all their Buildings
* If the Player does not respond to a Heartbeat signal (which could be the result of network error or the software being abruptly closed)
* If any violation was detected to the fair play rules of the system.