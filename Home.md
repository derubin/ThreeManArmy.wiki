Welcome to the ThreeManArmy wiki!
## Game Design
### Objective
An endless platform shooter game, where you have to go as far as you can, fighting enemies to continue on your way.

### Gameplay Mechanics
Like many older games, the control scheme will be fairly simple.  There will be a two buttons in the bottom left corner to move the character left and right.  There will also be two buttons in the bottom right corner to jump and shoot.

### Level Design
The game will feature several panels that are randomly cycled through to have a semblance of change, while reusing the same scenes repeatedly.  There will be limited movement backwards, enough to avoid things, but not enough to be completely out of the way, as the focus will be on going forward horizontally, occasionally having the option to move higher or lower.  


## Technical
### Scenes
* Gameplay
* MainScene
* Store

### Controls/Input
* Buttons and tap based menus
  * Left/Right Buttons
  * Jump/Shoot Buttons

### Classes/CCBs
* Scenes
  * Gameplay
  * MainScene
  * Store
* Nodes/Sprites
  * Characters (abstract superclass)
    * Hero
    * Enemy
    * Heavy Terror (Giant Robot)
  * Coin (abstract superclass)
    * Silver
    * Gold


## MVP Milestones
### Week 1 (7/6 - 7/10/2015)
* Implement platformer physics
  * Add gravity to all entities/objects
  * Hero movement
    * Left/Right
    * Jump
    * Shoot
* Control scheme for player

### Week 2 (7/13 - 7/17/2015) - _finishing a playable build_
* Enemies AI
* Boss battle every 10 panels, difficulty ramps up after every boss
* Implement Character Death - when enemies die, coins come out

### Week 3 (7/20 - 7/24/2015)
* Feedback and play testing
* Scene design -- randomly decided to an extent
* Save user data -- how many coins collected in each level

### Week 4 (7/27 - 7/31/2015) - _finishing core gameplay_
* Refine scenes -- play test
* Store - increase damage/speed of gun, jump height and speed of hero

### Week 5 (8/3 - 8/7/2015)
* Polish transitions between scenes
* Refine scenes - play test

### Week 6 (8/10 - 8/14/2015) - _finishing the polish_
* HighScores of distance, coins, and enemies defeated.
* Integrate analytics
* Screenshots
* Write game description for App store