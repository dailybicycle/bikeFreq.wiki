LoRa paired with local networks have a variety of implementations, usually optimized for distribution of information (e.g. sensor data, smart agro, etc.). By focusing on communication via LoRa at the level of the street over an urban scale, ***bikeFreq*** aims to derive an evolving implementation that is spatial, social, and interactive.

The game requires two or more players, each capable of sending and receiving signals via the LoRa protocol with attached LED indicator. During the beta phase, it is also recommended that at least one player have a laptop capable of updating the Arduino scripts, should the need arise.

This game is more fun when played out by bike, but can also be played on foot.  

[[images/Collage_photos_360x480.gif]]

#### Rules
* To begin the game, establish an urban arena of fixed size, such as:
    * A 4x4 city block area
    * An area of the city bounded by perimeter avenues and streets
    * An area of the city bounded by a center and maximum radius. 

* Position all the players along the perimeter edge of the arena, as far as possible from each other.
    *  Calibrate everyone's [RSSI](https://en.wikipedia.org/wiki/Received_signal_strength_indication) LED indicator such that, at this starting position, each indicator led should be lit red, for a very weak signal, or blue, for no signal received at all.
        * If the indicator shows as green, indicating too strong of a signal, then all players must recalibrate their RSSI range (see comments in code).

* After a pre-determined period of time, players must "Go" and begin to travel within the arena.
    * Players **must** travel towards the interior of the arena at start time. Traveling along the edge of the arena is not permitted until after an agreed-upon grace period or grace distance, such as 10 minutes or 2 blocks, respectively.

* The goal of the game is to find other players, using your RSSI LED indicator to gauge how far you are from another player. A green-lit led indicates that you are close enough to another player for you to have found each other. Stay stealthy and keep your eyes open!

* This game has a minimum of 2 winners, in the case of a 2-player game. There is never a single winner. 
    * It is possible for one player to "win" the game for another player, by sneaking up on that player within a winning range.