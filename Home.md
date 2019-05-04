Welcome to the Terra wiki!

This wiki will eventually contain instructions and useful information about Terra and it's use.

# Terra
Terra is a voxel engine composed of multiple modules. Currently, those are:

* [terra-core](core): public, safe and documented APIs
  * For manipulating blocks in the world, you only need this
* [terra-meshgen](meshgen): mesh generators to visualize data
  * texture management utilies
  * Uses only safe terra-core APIs; you'll need to provide the renderer
* [terra-offheap](offheap): implementation of terra-core that uses offheap memory
  * NOT A SAFE, PUBLIC API (memory corruption is *possible* if misused)
  * Direct usage in application code should be minimized
* [terra-io-files](io-files): terra-offheap data saving and loading using files
* [terra-server](net-server) 
 [terra-client](net-client): networking server and client using Aeron with terra-offheap
  * Not a full solution for multiplayer voxel game
* [terra-testgame](testgame): simple singleplayer voxel world
  
Hierarchy tree:
* terra-net-server
  * terra-net-client
    * terra-net-core
* terra-testgame
  * terra-offheap
    * terra-meshgen
      * terra-core
* terra-io-files
    
    
        
