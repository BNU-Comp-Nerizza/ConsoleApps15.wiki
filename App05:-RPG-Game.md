# Introduction
The [Dragon Vs Dino (DVD)](https://github.com/BNU-Comp-Nerizza/App05Mono) game is a simple 2D game similar to a space shooter game but the theme was changed into a Dragon and Dinosaur instead. The player moves a character around the screen and kills and enemy to gain a score and win the game.

The app was be developed using Visual Studio, C# and [MonoGame](https://www.monogame.net/) for any suitable platform such as Mobile Phone, Tablet, Games Console or Desktop using IOS, Android, Windows, Linux, PS4, XBox.  

# General Requirements (16 Marks) 
The game contains the following general features:

1. The player has 5 lives at the start of the game
2. The player can move “dragon” to destroy the enemy's dinosaur using bullets 
3. The dinosaur can spawn randomly within the game 
4. The player can score when they destroy the dinosaur.
5. If the player collide with the dinosaur it would decrease the player’s health
6. Game has only 1 level.
7. Objective is to kill all dinosaurs as many as possible and reach the score points 25 to win.
8. When the player has 0 health, it will end the game. 

#  Extra Features
1. Firing projectiles or spawning enemies. 
2. Game has splash screen/ menu screen

#  Background/ Theme
**Game theme** : Mesozoic era.

**Game Style**: 2D Game.

**Game Background Image**: A combination of nature(Mountains) and sky. 

**Game Background Music**: [Klee! by PikaSonic](https://www.youtube.com/watch?v=4bdGu7HF0yw&list=LL&index=13)

**Game Background Soundeffect**: Explosion from the Game Drag'n'Boom.

## Sample Images
### Game Background
![MonoGame](https://github.com/BNU-Comp-Nerizza/ConsoleApps15/blob/master/ConsoleAppProject/Images/App05-Images/RPG-background.png)
### Menu Background
![MonoGame](https://github.com/BNU-Comp-Nerizza/App05Mono/blob/master/App05Mono/Content/RPG-Menubackground.png)
### Player Sprite
![MonoGame](https://github.com/BNU-Comp-Nerizza/App05Mono/blob/master/App05Mono/Content/GreenDragon.png)
### Enemy Sprite
![MonoGame](https://github.com/BNU-Comp-Nerizza/App05Mono/blob/master/App05Mono/Content/Enemy.png)
### Bullet Sprite
![MonoGame](https://github.com/BNU-Comp-Nerizza/App05Mono/blob/master/App05Mono/Content/Bullet.png)

# Game Use Case Diagram (20 Marks)
![MonoGame](https://github.com/BNU-Comp-Nerizza/App05Mono/blob/master/App05Mono/ImagesDocumentation/App05-UMLDiagram(New).png)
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
![MonoGame](https://github.com/BNU-Comp-Nerizza/App05Mono/blob/master/App05Mono/ImagesDocumentation/App05-ClassDiagram.PNG)
# Game Testing
## Testing: Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Add a background image | No data entered | Background image is loaded | Background image is loaded | Pass |
| 02 | Add a background music | No data entered | Background music is loaded | Background music is loaded | Pass |
| 03 | Add dragon sprite | No data entered | Dragon sprite is loaded | Dragon sprite is loaded  | Pass |
| 04 | Move dragon up using W key | Key=W | Dragon moving up | Dragon did not move | Fail |
| 05 | Move dragon up using W key | Key=W | Dragon moving up | Dragon moving up | Pass |
| 06 | Move dragon down using S key | Key=S | Dragon moving down | Dragon moving down | Pass |
| 07 | Move dragon forward using D key | Key=D | Dragon moving forward | Dragon moving forward | Pass |
| 08 | Move dragon backward using A key | Key=A | Dragon moving backward | Dragon moving backward | Pass |
| 09 | Add bullet sprite | No date entered | Bullet sprite is loaded | Bullet sprite is loaded | Pass |
| 10 | Fire bullet | Key= Space Bar | Dragon are firing bullet | Bullets are not loading | Fail |
| 11 | Fire bullet | Key= Space Bar |  Dragon are firing bullet | Pass |
| 12 | Add enemy sprite | No data entered | Enemy sprite is loaded | Enemy sprite is loaded | Pass |
| 13 | Enemy spawning randonly | No data entered | Enemy spawning and moving | Enemy spawning but not moving | Fail |
| 14 | Enemy spawning randonly | No data entered | Enemy spawning and moving | Enemy spawning and moving | Pass |
| 15 | Adding Menu Background image | No data entered | Menu background image is loaded | Menu background image is loaded | Pass |
| 16 | Adding button sprite | No data entered | Button sprite is loaded | Button sprite is loaded | Pass |
| 17 | Selecting New Game Button | No data entered | The Game State is loaded | The Game State is loaded | Pass |
| 18 | Selecting Quit Game Button | No data entered | Exit Game | Exit Game | Pass |
| 19 | Check collision between enemy and dragon | No data entered | Dragon Health is decreasing | No Changes | Fail |
| 20 | Check collision between enemy and dragon | No data entered | Dragon Health is decreasing | Dragon Health is decreasing | Pass |
| 21 | Check collision between enemy and bullet | No data entered | Dragon Score is increasing | No Changes | Fail |
| 22 | Check collision between enemy and bullet | No data entered | Dragon Score is increasing | Dragon Score is increasing | Pass |
| 23 | Check collision between enemy and dragon | No data entered | Health is 0. Game ended | Health is 0. Game ended | Pass |
| 24 | Check collision between enemy and dragon | No data entered | Score is 25. Win Game | Score is 25. Win Game | Pass |
| 25 | Adding Sound Effect for collision | No data entered | Soundeffect is playing | Error Message. Soundeffect is not loading | Fail |
| 26 | Adding Sound Effect for collision | No data entered | Soundeffect is playing | Soundeffect is playing | Pass |
| 27 | Adding reload button | No data entered | Reload button is loaded | Reload button is loaded | Pass |
## Example Finished Game
## Screen Shots (16 Marks)
### Game Start
![MonoGame](https://github.com/BNU-Comp-Nerizza/App05Mono/blob/master/App05Mono/ImagesDocumentation/GameSC(Start).png)
### Game Middle
![MonoGame](https://github.com/BNU-Comp-Nerizza/App05Mono/blob/master/App05Mono/ImagesDocumentation/GameSC(Middle).png)
### Game End (Win)
![MonoGame](https://github.com/BNU-Comp-Nerizza/App05Mono/blob/master/App05Mono/ImagesDocumentation/GameSC(Win).png)
### Game End (Lose)
![MonoGame](https://github.com/BNU-Comp-Nerizza/App05Mono/blob/master/App05Mono/ImagesDocumentation/GameSC(Lose).png)
## Game Walkthrough (46 Marks awarded in Testing)
*A live demonstration or video of winning the game*
*An live demonstration or video example of loosing the game*
# Evaluation (20 Marks)
*The student should add five limitations or useful extensions that could be added to the application*
1. Improvement: Game need more level or difficulty
2. Improvement: Game need more variety of enemies
3. Improvement: Need to add animation to the sprites
4. Improvement: Add retry button when the game ends 
5. Improvement: Game need 2 or more players 