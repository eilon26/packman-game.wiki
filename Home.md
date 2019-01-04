#  **Welcome to the packman-game wiki!**

# **Description of auto algorithm and its system structure:**
the main class is MyFrame that extends JFrame. it responsible for 
the GUI buttons.  into MyFrame we add the class mainJpanel that extends JPanel and implements MouseListener. this is the core class that connected  all the system together.

**the auto system that we build basically work like that:** 
the player goes to the closest fruit until no fruit has left. for this the " mainJpanel" use the "advence_dijkstra" class ( "advence_dijkstra" class use  "advence_dijkstra_node" class in order to represent a node in the " dijkstra" algorithm. more over it use the class "cross" in order to determine who is the neighbors of some node) in order to execute the " dijkstra" algorithm and find the shortest route from one point to another - "dijkstra route". Moreover it use "closet_fruit" class to find the "dijkstra route" from the player location to some fruit location. it calculate that for all the fruits and choose  the shortest route. than the "mainJpanel" go through it. than again and again until there is no more fruits.

above the basic algorithm we add some terms in order to improve the algorithm:
**the first one:**
if the fruit is one of the fruits that the packmans are going to eat soon we will pass tham.
for this algo we use the class fruit_group that implements Set<fruit> and the class fruit_group_layer implements Set<fruit_group>.
their responsible is to divide the fruits into groups by their distance from each other (without consider the boxes). 
the class fruit_group_layer has the method fruits_related_to_pachmans that return the fruits that the packmans are going to eat soon

**the second one:**
if the player pass closed to some fruit he will change his destination fruit to this fruit and than continue  by the regular  algorithm. 
for this "mainJpanel" use " deal_with_fruit" class 

**the third  one:**
if the player pass closed to some pachman he will change his destination fruit to this pachman and than continue  by the regular  algorithm. 
for this "mainJpanel" use " deal_with_pachman" class 

**the forth one:**
if a ghost is going to kill the player, the player won't go to his destination fruit will make a detour and than continue  by the regular  algorithm. 
for this "mainJpanel" use  "deal_with_ghost" class

**the fifth one:**
this algorithm  is not like the other. it responsible for the starting point of the player.
for this "mainJpanel" use "starting_point" class. this class has the static method "find" that by " fruit_group_layer" class take the groups of the fruits that not related to a packman find the 2 groups with the longest distance between tham( the distance calculate by "advence_dijkstra" class) and choose to start from a random fruit of the bigger group.

# **How to play the game:**
**game rules:**
the game purpose is to finnish all the fruits <a href="https://imggmi.com" target="_blank"><img src="https://cdn1.imggmi.com/uploads/2019/1/4/23f23352058a84a35bf63116fd51df97-full.png" border="0"/></a>.
during  the movement of the player <a href="https://imggmi.com" target="_blank"><img src="https://cdn1.imggmi.com/uploads/2019/1/4/23fff9716f77501da1972b373a496ad8-full.png" border="0"/></a> he is not allow to touch the boxes. every touching he will loose 1 point.
during  the movement of the player the ghosts <a href="https://imggmi.com" target="_blank"><img src="https://cdn1.imggmi.com/uploads/2019/1/4/73326a9bdc654548db8871f40a22a9b6-full.png" border="0"/></a> will try to reach him. if they will touch him he will loose 20 points and then for 3 second another touching like this will do nothing.
during  the game the packmans <a href="https://imggmi.com" target="_blank"><img src="https://cdn1.imggmi.com/uploads/2019/1/4/7cf0ba5016c5b1917f7eea01fb3607f6-full.png" border="0"/></a> are also moving and trying to eat fruits. they can go through boxes

press on "file" then press "load" to choose a csv file to load the game from, and press "open".
<a href="https://imggmi.com" target="_blank"><img src="https://cdn1.imggmi.com/uploads/2019/1/4/d1171e8a2b256302799db9ffb366d75e-full.png" border="0"/></a>

**for the manual game:**
pess "start" then press "start manual" 

<a href="https://imggmi.com" target="_blank"><img src="https://cdn1.imggmi.com/uploads/2019/1/4/bcad857c9e1f171038e5abb367ef4ef8-full.png" border="0"/></a>

press on the screen (somewhere without boxes) to choose your starting point

<a href="https://imggmi.com" target="_blank"><img src="https://cdn1.imggmi.com/uploads/2019/1/4/0658b1006d5b480ba01d1c1cbfea89a9-full.png" border="0"/></a>

then the player start move up, in order to change his dirction press again somewhere on the screen
the player will change his dirction to the direction of the pressing, he will continue until 
the next pressing or until end of the game

**for the auto game: **
pess "start" then press "start auto"

<a href="https://imggmi.com" target="_blank"><img src="https://cdn1.imggmi.com/uploads/2019/1/4/367ee8dad9d1976b1b73770bffe7454d-full.png" border="0"/></a>

the game will run auto until end of the game.



