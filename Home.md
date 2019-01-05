#  **Welcome to the packman-game wiki!**

# **Description of auto algorithm and its system structure:**
The main class is MyFrame that extends JFrame. it responsible of 
the GUI buttons. MyFrame adds mainJpanel class that extends JPanel and implements MouseListener. This is the core class that connects the entire system together.

**The auto system that we build basically work like that:** 
The player goes to the closest fruit until no more fruits left. For this the "mainJpanel" uses the "advence_dijkstra" class ("advence_dijkstra" class uses "advence_dijkstra_node" class in order to represent a node in the "dijkstra" algorithm. More over it uses the class "cross" in order to determine who are the neighbors of a node) in order to execute the "dijkstra" algorithm and find the shortest route from one point to another - "dijkstra route". Moreover it use "closet_fruit" class to find the "dijkstra route" from the player location to a fruit location. It calculate that for all the fruits and chooses the shortest route. Than, the "mainJpanel" go through it. Than again and again until there are no more fruits.

**Above the basic algorithm we add some terms in order to improve the algorithm:**

**The first one:**
If the fruit is one of the fruits that the packmans are going to eat soon we will pass them.
For this algo we use the class fruit_group that implements Set<fruit> and the class fruit_group_layer that implements Set<fruit_group>.
Their responsibility is to divide the fruits into groups by their distance from each other (without consider the boxes). 
The class fruit_group_layer has the method fruits_related_to_pachmans that returns the fruits that the packmans are going to eat soon.

**The second one:**
If the player passes close to a fruit he will change his destination fruit to this fruit and than continue by the regular  algorithm. 
For this "mainJpanel" uses " deal_with_fruit" class.

**The third  one:**
If the player passes close to a pachman he will change his destination fruit to this pachman and than continue by the regular algorithm. 
For this "mainJpanel" uses " deal_with_pachman" class.

**The forth one:**
If a ghost is going to kill the player, the player won't go to his destination fruit, will make a detour and than continue by the regular algorithm. 
For this "mainJpanel" uses  "deal_with_ghost" class.

**The fifth one:**
This algorithm is not like the others above. It is responsible of the starting point of the player.
For this "mainJpanel" uses "starting_point" class. This class has the static method "find" that by "fruit_group_layer" class takes the groups of the fruits that are not related to a packman, finding the 2 groups with the longest distance between them(the distance calculate by "advence_dijkstra" class) and chooses to start from one of the 2 farest fruits inside the bigger group.

# **How to play the game:**
**Game rules:**
The game purpose is to finish all the fruits <a href="https://imggmi.com" target="_blank"><img src="https://cdn1.imggmi.com/uploads/2019/1/4/23f23352058a84a35bf63116fd51df97-full.png" border="0"/></a>.
during  the movement of the player <a href="https://imggmi.com" target="_blank"><img src="https://cdn1.imggmi.com/uploads/2019/1/4/23fff9716f77501da1972b373a496ad8-full.png" border="0"/></a> he is not allow to touch the boxes. every touching he will loose 1 point.
during  the movement of the player the ghosts <a href="https://imggmi.com" target="_blank"><img src="https://cdn1.imggmi.com/uploads/2019/1/4/73326a9bdc654548db8871f40a22a9b6-full.png" border="0"/></a> will try to reach him. if they will touch him he will loose 20 points and then for 3 second another touching like this will do nothing.
During  the game the packmans <a href="https://imggmi.com" target="_blank"><img src="https://cdn1.imggmi.com/uploads/2019/1/4/7cf0ba5016c5b1917f7eea01fb3607f6-full.png" border="0"/></a> are also moving and trying to eat fruits. They can go through boxes

**Loading the game:**
Press on "file" then press "load" to choose a csv file to load the game from, and press "open".
<a href="https://imggmi.com" target="_blank"><img src="https://cdn1.imggmi.com/uploads/2019/1/4/d1171e8a2b256302799db9ffb366d75e-full.png" border="0"/></a>

**For the manual game:**
Press "start" then press "start manual" 

<a href="https://imggmi.com" target="_blank"><img src="https://cdn1.imggmi.com/uploads/2019/1/4/bcad857c9e1f171038e5abb367ef4ef8-full.png" border="0"/></a>

Press on the screen (somewhere without boxes) to choose your starting point

<a href="https://imggmi.com" target="_blank"><img src="https://cdn1.imggmi.com/uploads/2019/1/4/0658b1006d5b480ba01d1c1cbfea89a9-full.png" border="0"/></a>

Then the player start move up, in order to change his dirction press again somewhere on the screen
the player will change his dirction to the direction of the pressing, he will continue until 
the next pressing or until end of the game.

**For the auto game:**
Press "start" then press "start auto"

<a href="https://imggmi.com" target="_blank"><img src="https://cdn1.imggmi.com/uploads/2019/1/4/367ee8dad9d1976b1b73770bffe7454d-full.png" border="0"/></a>

The game will run auto until end of the game.

**clear the screen:**
Press "clear screen" then press "clear".
