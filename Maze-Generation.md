Maze generation is carried out in the folder \Code\Map\

The following classes generate different maze types:

* IslandGenerator.cs
* MapGenerator.cs
* CorridorCaveGenerator.cs

Which all inherit from the class CustomGenerator.cs

All three use the overriden method Build() to generate a map which outputs the class Level.cs that encapsulates the level data.

The folder \Code\Environment\ contains the classes which represent dungeon structures (e.g. floors, doors etc) and are used by the above generators.

## Waypoints

As an aid to monster intelligence when a map is generated waypoints are also generated. A waypoint (WP) is a coordinate in the centre of a room that contains a list of other WPs in rooms that are directly connected via corridors. In that way an interconnected list of WPs is generated and is used by the monster AI system as means of navigating between rooms.

The following map

	#####	##### 
	# 0 #---# 1 #
	#####	#####
	  |
	#####
	# 2 #
	#####

Would have a waypoints list of

```
0 : 1,2
1 : 0
2 : 0
```
which can be represented as 

```
digraph g
{
	0 -> 1
	0 -> 2
	1 -> 0
	2 -> 0
}
```



using GraphViz notification.
