Welcome to the ThreeManArmy wiki!
## Game Design
### Objective
An endless platform shooter game, where you have to go as far as you can, fighting enemies to continue on your way.

### Gameplay Mechanics
Like many older games, the control scheme will be fairly simple.  There will be a two buttons in the bottom left corner to move the character left and right.  There will also be two buttons in the bottom right corner to jump and shoot.

### Level Design
The game will feature several (10?) panels that are randomly cycled through to have a semblance of change, while reusing the same scenes repeatedly.  These panels will each act like a small portion of a large level, each about the size of two phone screens.  They will join together in game, so that it appears as a seamless endless game.

In order to limit memory usage, only the previous panel or two will be saved, limiting the backwards movement, as it is a game that focuses on moving forward.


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
### Week 3 (7/6 - 7/10/2015)
* Implement platformer physics -- DONE
  * Add gravity to all entities/objects
  * Hero movement
    * Left/Right
    * Jump
    * Shoot
* Control scheme for player -- DONE

### Week 4 (7/13 - 7/17/2015) - _finishing a playable build_
* implement changes from one-on-one
* Enemies AI  -- Generalize to apply to all enemies (IN PROGRESS)
* Implement Character Death - when enemies die
* Scrolling and repeating scenes

### Week 5 (7/20 - 7/24/2015)
* Feedback and play testing
* Panel design -- randomly decided to an extent
* Save user data -- how many coins collected in each level
* When enemies die, coins come out
* Get Boss battle mechanic working (revisit when further developed)

### Week 6 (7/27 - 7/31/2015) - _finishing core gameplay_
* Refine scenes -- play test
* Store - increase damage/speed of gun, jump height and speed of hero

### Week 7 (8/3 - 8/7/2015)
* Polish transitions between scenes
* Refine panels - play test

### Week 8 (8/10 - 8/14/2015) - _finishing the polish_
* HighScores of distance, coins, and enemies defeated.
* Integrate analytics
* Screenshots
* Write game description for App store