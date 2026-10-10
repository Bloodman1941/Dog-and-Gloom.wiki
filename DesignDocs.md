# Team Project Design Documentation

### Created By: Jehanna Fisher, Nathan Ely, Monica Monterrosa Morales Created On: 10/10/2026

## Contents
This page contains a UI mockup project design, a UML Component Diagram, and a UML Class Diagram



## UI Mockup Project Design
The image below shows the UI Mockup Project Design, featuring several UI buttons and displays.

Image by Nathan Ely
<img width="1186" height="661" alt="UI Mockup, Created by Nathan" src="https://github.com/user-attachments/assets/1b3fa39e-71f0-417d-89be-cacf888a8c44" />

## UML Component Diagram
This is our UML component diagram for Dog and Gloom. It shows the main parts of our game and how they work together. The Dungeon System spawns enemies through the Enemy System, and both the enemies and the player use the Combat System to handle attacks and damage. The Input System handles the player’s movement and attack controls. The NPC and Shop System connects to the player for gear and progression updates, while the User Interface shows information like health and level. Each box represents a game system, and the dashed arrows show which systems depend on others. This helps us see how the different parts connect to make the game work.

Image by Monica Monterossa
<img width="1262" height="612" alt="Component Diagram, Created by Monica" src="https://github.com/user-attachments/assets/810ab509-6174-4c56-86b3-4196f2da8f5c" />

## UML Class Diagram
This is our UML class diagram for Dog and Gloom. It also showcases the relationships between the classes in the diagram. The central class is located in the center of the diagram titled “Player”. This class controls all the main interactions for the player, as well as branching many of the other diagrams together. It uses the function “consume()” to interact with the NPC class. The NPC class can utilize the shop class using openShop(), and the shop can call “Item” classes by calling the function sellObject(). The Item class has a generalization relationship between Weapon, Gear, and Consumables. Consumables do not connect to the Player class because there is no inventory system in the game, meaning that items are consumed when purchased. The “Weapon” class and “Gear” class are connected to the player and can be modified using equip(). The Player class is also connected to the “Enemy” class and “Boss” class and interacts with them by using attackEnemy(). The enemy and boss spawning is handled by the “Dungeon_Level” class, which calls them by using spawnEnemies(). The Enemy, Boss, Dungeon_Level, and NPC class do not have a directed relationship towards the player since they can all exist independently from the Player class. The variable types connected to the class depend on the context they are being used in. Enemy has a variable “location” that is a Tuple because it relies on an X, Y position, but NPC’s “location” is a String because it depends on the name of the location that the NPC appears in.


Image by Jehanna Fisher
<img width="1623" height="700" alt="Class Diagram, Created by Jehanna" src="https://github.com/user-attachments/assets/1ef71111-5cd2-415b-b34e-cf2b6dddcb79" />
