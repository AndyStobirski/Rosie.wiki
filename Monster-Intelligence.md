# Introduction

The folder \Code\Actors\ contains the classes which represent game monsters. The class NPC.cs inherits from Actor.cs, the base class for both the player and any NPCs.

The class Script.cs is an abstract class for defining NPC behaviour, with derived classes containing specific behaviours. A script (e.g ScriptZombie.cs) is assigned to an NPC's script property, and to make and to get the NPC to do something the method Act() is called.

## Script.cs
This is the base class for behaviour scripts and contains several primitive behaviour methods.

The class ScriptZombie.cs contains the simplest implementation of behaviour whereby a check is made if the creature can see the player, if true, checks if can attack, if yes, attacks else move toward player etc etc

## Wandering

When the map is generated a series of waypoint are created which correspond to each wrong. Each waypoint contains a list of the waypoints of any rooms that are connected to it. When a monster is created it is assigned a target waypoint, and when the script.cs method Wander() is called it will advance towards the target by one square. When the target is reached a random neighbouring way point is found and set as the new target.