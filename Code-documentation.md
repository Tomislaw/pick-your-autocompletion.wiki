# Code documentation

## Astar.cs

Astar class is responsible for finding path for enemies.
As the name suggest, A* algorithm is used for pathfinding.

Comparing to top down games, a lot of different factors have to be included for 2D platformer.
Character might be in different states (jumping, failing, on ladder, swimming, flying or walking).
All of these states have to be included for path finding. Character which can't climb ladder cannot be requested to use them to reach different destination. Character which is faster and can jump higher will traverse through higher gaps than others.

There are special properties used in finding path which are not present in default A* implementation

`jumpHeightLeft` - height (y) of how many tiles before character starts falling,
is set when searching at the beginning of the jump node and decreased by 1 for each consecutive node on y axis,
when reaches 0, will discard any nodes above character

`jumpDistanceLeft` - distance (x) of how many tiles character can traverse during jump,
is set when searching at the beginning of the jump node decreased by 1 when for each consecutive node on x axis,
when reaches 0, will discard any nodes on the left and the right side of character.

`Spike` - is tile is spike, character will try to never cross through this node

`Ladder` - if node is on ladder tile, characters which can use ladders can move upwards and downwards without jumping

`Platform` - if node is platform, characters can jump through it or walk on it

`Destroyable` - if node is on tile which can be destroyed, dynamic tiles like chests can be destroyed

Pathfinding algorithms tend to stuck in infinite loop and are very resource heavy.
It is best practise to make them easily interruptible, have additional exit points and offload the work to different thread.

Unfortunately our implementation is using Tilemap::GetColliderType and Tilemap::GetInstantiatedObject functions which can be run only on main thread.
The best behavior will be caching whole map before starting the game so we can find path on separate thread.
For now function execution is split between multiple frames thanks to IEnumerator so we don't have random freezes during game.

AStar::FindPath
is returning IEnumerator<FindPathStatus>,
it is called every frame until `Finished` is set to true

`PathFound` is returning if pathfinding could find the path to the target or not

`Path` is returning path to the target if PathFound is true, or path to the closet point near target it can move tou if PathFound is false
returns null if `Finished` is false

Function accept these arguments:
- `Vector2Int Start` - character starting location
- `Vector2Int End` - character destination
- `int SizePerBatch = 10` - how many nodes can be checked on one frame
- `int MaxSize = 600` - how many nodes can be checked before return PathFound=false
- `CancellationToken ct` - used for cancelling function from external process

## BasicAi.cs
BasicAi class is responsible for npc behavior.

Ai implementation contains 3 main components,
* `State` - current state of npc
* `Action` - what NPC have to do during specific `State`
* `Activator` - when activated then `State` of npc is changed

AI components are created as separate Scriptable Objects,
It is done that way so it is possible to easily prototype different behaviors and reuse overlapping behavior from multiple npcs.

When `Activator` is triggered, NPC is changing state resulting in changing actions it is currently executing.

![basicAi](https://user-images.githubusercontent.com/29047748/175108451-62bc791b-f1e0-4ba3-a5fd-1cffaf21804d.svg)

