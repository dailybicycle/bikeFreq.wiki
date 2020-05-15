## Discovering Uses
Both LoRa and mesh networks have a variety of implementations, usually optimized for distribution of information. By focusing on communication via LoRa at the level of the street over an urban scale, DIY_intranet hopes to derive implementations that are spatial, social, and interactive, in addition to also being forms of information distribution.

## Use Cases

### Find a Friend Game
To play this game, you need 1 or more players, each capable of sending and receiving signals via LoRa with an RSSI led indicator. This game is designed to be played on bike, but can also be played on foot.

#### Rules
* To begin the game, establish an urban arena of fixed size, such as:
    * A 4x4 city block area
    * An area of the city bounded by perimeter avenues and streets
    * An area of the city bounded by a center and maximum radius
* Position all the players along the perimeter edge of the arena, as far as possible from each other, with no line of sight between any of the players.
    *  Calibrate everyone's RSSI indicator such that, at this starting position, everyone's rssi indicator led should be             lit red, for a very weak signal, or blue, for no signal received at all. 
    * If the signal strength reads too strong, then all players must recalibrate their RSSI range (see code)

* Upon a pre-determined time, players must "Go" and begin to travel within the arena.
    * Players **must** travel towards the interior of the arena at start time. Traveling along the edge of the arena is not permitted until after a grace-period or grace-distance, such as 10 minutes or 2 blocks, respectively.

* The goal of the game is to find other players, using your RSSI led indicator to gauge how far you are from another player(s). A green-lit led indicates that you are close enough to another player(s) for you to have found each other.

* This game never has a single winner. There is a minimum of 2 winners, in the case of a 2-player game.
    * It is possible for one player to "win" the game for another player, by sneaking up on that player within a winning range.

***

### Emergency Communication
LoRa can transmit text, albeit at slow speeds and in very small quantities. A local, DIY_intranet would be completely independent of regional internet disruptions, and so could serve as a useful, redundant system for communications during emergency scenarios.

***

### Transit Alerts 
A LoRa module's small form factor and low energy usage means that a network node could be placed in a remote location with minimal maintenance. Power could be provided via batteries and/or a small solar panel. 

This system could be mounted on local transit systems, such as above-ground trains and buses. The LoRa module could transmit information within a radius determined by the travel of a train or bus through the city. 

Transit nodes could be shared by many people, or individuals could plant their own devices to create a custom urban feed.