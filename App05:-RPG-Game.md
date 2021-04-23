# Introduction
This app will a create a simple 2D game similar to PacMan where the player moves a character around the screen eating, picking up or shooting some item, whilst other actors (objects that also move around) hinder or get in the way of the player's character completing their mission.    

The app must be developed using Visual Studio, C# and [MonoGame](https://www.monogame.net/) for any suitable platform such as Mobile Phone, Tablet, Games Console or Desktop using IOS, Android, Windows, Linux, PS4, XBox.  

# General Requirements (16 Marks) 
1. The game must contain the following general features
2. The player has 3 lives at the start of the game
3. The player can move “dragon” to destroy using bullets the enemy's dinosaur
4. The dinosaur can spawn randomly within the game 
5. The player can score when they destroy the dinosaur.
6. If the player collide with the dinosaur it would decrease the player’s health
7. Game has only 1 level.
8. Objective is to kill all dinosaurs as many as possible. 

#  Extra Features
By far the simplest game to go for is one where each sprite is simply a single image, and the player controlling the player sprite can only move in 2 or 4 directions.  The following extra features are ranked in order of difficulty.
1. Player or other Sprite moves in all directions.
2. Sprites with a single animation
3. Sprites with one animation for each of 4 directions.
4. Sprites with unlimited animations.
5. Firing projectiles or spawning enemies.
6. Spawning animated enemies.     

PLEASE GET A GAME WORKING WITH SIMPLE SPRITES FIRST AND THEN ADD ONE OR MORE OF THESE EXTENSIONS.
The majority of the marks > 70% are for a simple working game.

#  Background/ Theme:

1. Game theme would be a mesozoic era, the background would be a combination of nature and sky. 
2. Game sound effect includes background music and explosion sound effect 
3. Game style would be 2D game 

## Sample Images: 
### Game Background
![MonoGame](https://github.com/BNU-Comp-Nerizza/ConsoleApps15/blob/master/ConsoleAppProject/Images/App05-Images/RPG-background.png)
### Menu Background
![MonoGame](https://github.com/BNU-Comp-Nerizza/ConsoleApps15/blob/master/ConsoleAppProject/Images/App05-Images/SpalshBG.png)
### Player and Enemy Sprite
![MonoGame](https://github.com/BNU-Comp-Nerizza/ConsoleApps15/blob/master/ConsoleAppProject/Images/App05-Images/BlueDragonFlying.png)
![MonoGame](https://github.com/BNU-Comp-Nerizza/ConsoleApps15/blob/master/ConsoleAppProject/Images/App05-Images/Pterodactyl.png)

# Game Use Case Diagram (20 Marks)
![MonoGame](https://github.com/BNU-Comp-Nerizza/ConsoleApps15/blob/master/ConsoleAppProject/Images/App05-Images/App05-UMLDiagram.PNG)
# Use Case Descriptions (20 Marks)
1. Run the Game - It would load the game menu background and buttons which links to different selections.
2. Select from menu - The player must select between Start Game option or Exit Game option. 
3. Exit game - One of the menu selection, it would end the game
4. Start the game - It would load all necessary attributes to start the game including loading the sprites, background Image and background music
5. Load Sprite - loading the sprite includes draw and load the player’s sprite (dragon), and enemy’s dragon
6. Loading background image - the game would draw and load the background image of the game
7. Loading background music - the game would load the background music 
8. Loading player dragon - It would load the stats for the player including the lives (3) and score (0)
9. Control the dragon - allow user to control the player dragon using keys and allows user to shoot bullets 
10. Loading enemy dragon - it would randomly load the enemy dragon as an obstacle to the player’s dragon
11. Use bullet - if the player use bullet, it would load the bullet sprite; if the bullet collide to the enemy’s dragon it would be destroyed
12. Update Score - if the bullet is collided with the enemy’s dragon it would add the score. 
13. Collide to dragon - if the enemy dragon collided with the player’s dragon it would decrement the player’s health; if the health is less than 3 the game would end

# Game Class Diagram (20 marks)
*This must be reverse engineered after coding is completed*
# Game Testing
## Example Finished Game
![Andrei's 3rd Game](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/App05Template.JPG)
## Screen Shots (16 Marks)
*At least 4 screen shots Game start, middle and ending (win and lose)*
## Game Walkthrough (46 Marks awarded in Testing)
*A live demonstration or video of winning the game*
*An live demonstration or video example of loosing the game*
# Evaluation (20 Marks)
*The student should add five limitations or useful extensions that could be added to the application*
1. Improvement, Extension or limitation
2. Improvement, Extension or limitation
3. Improvement, Extension or limitation
4. Improvement, Extension or limitation
5. Improvement, Extension or limitation