Welcome to the ironseed_fpc wiki! [Or, in this case, the notes jotting pad]

Current Bugs that need squashing:

1) Loading a save game from an empty save slot will result in the termination of IronSeed.  This really should be handled more elegantly, with the save slot being described as "empty" and the load option for that slot being unavailable.
2) Termination of IronSeed due to a bug can result in the situation where attempting to run IronSeed again will result in an immediate out of memory error, and the termination of IronSeed again.  Waiting a reasonable amount of time can allow IronSeed to be run again, but this should really not be necessary.

ToDo:
Graphically Ironseed is quite nice, however things have moved on and it would be nice to up the graphics quality of the planets, portraits, and perhaps comms.

Gameplay wise it seems fine as is, but if something can be improved to make it more playable in certain cases, then this really should be applied.  Typically some gameplay and UI elements are a product of their time, when there really was no better method or way of doing it on the given hardware at the time [Check "Captive" by MindScape for an excellent way of implementing a UI in a limited hardware scenario], however my main concern will be UI limitations that are now unnecessary.