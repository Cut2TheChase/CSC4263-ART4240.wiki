Welcome to the UPtown Pigeon gaming wiki!


# Team

|Name	           |GitHub Name	        |General Role             |
|------------------|:-------------------|:------------------------|
|Mitchell Aucoin   |mightyadamyoung	|User Interface           |
|Steven Bernard	   |Cut2TheChase	|Artifical Intelligence   |
|Spencer Bogran	   |Spoinker	        |Artist                   |
|Michael Marchese  |cheesetiger251	|Level Design             |
|Jonathan Nguyen   |JonOfThan	        |Scripting, Documentation |





# [Gameplay/Genre](https://github.com/Cut2TheChase/CSC4263-ART4240/wiki/GamePlay-Genre)

The Gameplay is a 2.5D side scrolling "beat-em up" with Platforming/puzzle solving elements. The general concept consists of defeating enemies as you move from left to right until you reach the end of each level where the player must defeat a Boss.  This is very much in the style of Castle Crashers (One of our main influences as detailed in the [Influences](https://github.com/Cut2TheChase/CSC4263-ART4240/wiki/Influences) page).

However, we have added a twist to the basic concept, and added puzzle elements that must be solved for story/level progression or for various optional items.

The story of the game follows a child through a world composed of dreams and nightmares colliding. In this dreamscape the child must traverse both deadly enemies and tricky puzzles to regain his lost memories hidden throughout. While we have many ideas of different areas that delve into different aspects of the mind and human psyche, for this project we are going to focus solely on the first level which takes place in a dark forest. In this level the child will have to face his fears of the dark and isolation. The player (as the child) will have to overcome shadowy creatures alone to reach the goal finding memories along the way that will shed some light on the story.

In addition to a health bar (which comes standard in many games) the player will also have a confidence meter which will represent the child's confidence as different obstacles and challenges are met. The goal is to have the confidence meter be used for special abilities which are as of yet undefined. Also the meter will go up when the player successfully strikes an enemy and down when struck by an enemy. 


# [Plot Summary](https://github.com/Cut2TheChase/CSC4263-ART4240/wiki/Plot-Summary)

# [Influences](https://github.com/Cut2TheChase/CSC4263-ART4240/wiki/Influences)
### [Castle Crashers](https://www.youtube.com/watch?v=9d0VXoJ5qyc) 
Castle Crashers is a great example of a 2.5D Brawler, and is our main influence for this aspect of the game. We have looked at this game majorly for our movement both for the camera and the Player.
   ![](http://www.mobygames.com/images/shots/l/430538-castle-crashers-xbox-360-screenshot-dive-in-and-throw-combos.jpg)

### [Limbo](https://www.youtube.com/watch?v=wUc7hQvBdNs)
Limbo has a lot of great story and puzzle elements, and these parts of Limbo are a great place to look at to tell a story that is cohesive, but also that is not obviously stated which which is important for the story in our game. Also the idea of exploring a foreign world is exciting to look into.
   ![](http://img1.wikia.nocookie.net/__cb13/limbo/images/5/50/Wiki-background)

### [Braid](https://www.youtube.com/watch?v=dELboJ9Miio)
Braid has some strong puzzle elements, as well as an expressive watercolor style. The puzzles are insightful for our puzzle mechanics, as Braid uses a simple mechanic to make increasingly more difficult puzzles. The watercolor style is what inspired us for our background art assets to give the background a more "dreamlike" style.
   ![](http://learningworksforkids.com/wp-content/uploads/Braid-screen01.jpg)
# [Level Design](https://github.com/Cut2TheChase/CSC4263-ART4240/wiki/Level-Design)

### Scene Design 

The game will be broken into basically three types of scenes differentiated entirely by the action of the camera.  

   1. The Default screen style will be a "Dynamic" camera that follows the players movement both horizontally and vertically in the 2.5D game space.  

   2.  The second type of scene style will involve a "Static" camera.  In this scene the camera will remain motionless as the player moves around the 2.5D space.  The player can move around within the confines of the camera's view, but will be unable to move past the edge of the camera sightlines.  

   3.  The final will be a "Hybrid" camera style and will involve the camera moving dynamically within a defined static space.  In other words the camera will follow the player dynamically until certain x or y values are reached at which point the camera and the player will be unable to move any further in the given direction. 

### GameFlow
The goal is to design the game in such a way as to avoid unnecessary breaks in the flow of gameplay.  We seek to strategically teach the player through gameplay as they progress through the game, as opposed to implementing formal text based or cutscene based tutorials.

The Levels sequence of events is as follows:

1. Player begins in an empty scene with a wall to their left
   * The player is forced to move forward teaching the ultimate goal of left to right traversal of the level
   * Player is introduced to dynamic camera movement 
2. Player encounters single enemy spawning directly to right of player.  Upon enemy spawn health bar is displayed and becomes full
   * Player is introduced to simple button mashing attack mechanic
   * Player is introduced to antagonist of game and the qualifications of losing a life (losing all health)
3. Player Encounters multiple enemies that spawn around the player. (Enemies behind player spawn out of aggro range initially)
   * Although player knows to move forward the player now sees enemies can appear in any direction
   * Player is introduced to range of weapon as he/she fights enemies in multiple locations in the 2.5D Space
   * Player introduced to Static camera scene, which requires a condition (killing the enemies) before allowing the player to progress
   * Player shown the Player character may need to move left to accomplish an objective before being able to progress
4. Player falls vertically down into an unavoidable trap.  Must jump to escape.
   * Player introduced to the jumping mechanic
   * Seed planted for future platforming
5. Player encounters first Static camera lock event in which all enemies must be killed.  
   * Player receives first memory upon completion (must be picked up before progress can be made)
   * Player associates memory with progression (be it story or otherwise)
6. Player receives fishing rod from memory, and fishing rod attack animation is automatically shown to player upon acquisition
   * Player shown memories can grant special items
   * Player shown fishing rod has a longer range than primary weapon
6. Player encounter 2nd Static camera lone enemy is placed out of reach of character sword forcing player to attack with fishing rod. Attacking with fishing rod pulls enemy to player without killing it allowing for further progress.
   * Player shown fishing rod pulls enemies to the player
   * Player shown fishing rod does less damage than primary weapon
   * Player shown fishing rod can stun enemies
   * Player associates fishing rod with puzzle solving
   * Player shown he/she must switch between fishing rod and sword to defeat enemies
7. Player encounters screen with enemies and impassable crevice with object on side opposite player.  The object should have a strong indication it can be moved.  Player will naturally attempt to use fishing rod on box because it is the only item introduced which has interacted with objects at range
   * Player shown fishing rod can interact with both enemies and world objects
   * fishing rod further associated with puzzle solving
8. Player battles through more enemies to break up tutorial and basic beat em up fun
9. Player eventually encounters screen with similar design to object previously encountered.  This object, however, is on a higher plane than the player and pulls the player to it. Allowing player to pass impassable terrain.
   * Player shown fishing rod can attack diagonally in addition to horizontally 
   * Player shown some objects are pulled to you while others pull you to them when the fishing rod is used
10. Player is introduced to flying enemies that dive
   * Player may time the enemies dive with their swings to deal damage.
   * Player may use the fishing rod to pull flying enemies to the ground before being able to deal damage to them.
11. Player must traverse a platforming puzzle
   * Player must jump on platforms and move up and down the screen to get through this puzzle.
12. Player must traverse a puzzle similar to previously implemented puzzles while dealing with attacks from enemies
   * The puzzle will be similar in complexity to previously given challenges but will also feature enemies that block key elements of the puzzle so that they must be defeated to effectively solve the puzzle
14. Obligatory pre-boss checkpoint
   * Checkpoint will have restorative resources to help the player prepare for the challenge ahead 
15. Boss and collection of first major memory
   * The Boss will consist of a large ancient tree possessed by a dark force
   * The Boss will drop previously encountered enemies from its branches
   * The enemies will either drop more as the battle progresses or they will be dropped at regular intervals
   * After completing the battle the player will receive a major memory memory which will progress the plot by giving insight into the boys memories



# [Implementation](https://github.com/Cut2TheChase/CSC4263-ART4240/wiki/Implementation)
1. User Interface
   * For the user interface we will be using a combination of the built in Unity GUI elements and advanced object manipulation
   * For Scene transitions between different stages of the game (start screen, gameplay, gameover,...) we will most likely rely heavily on the built in GUI to code transitions to GUI buttons while ingame UI features will most likely refer more heavily on object manipulation. For example the health and confidence bars may be best implemented using an Arraylist of objects. It is unclear at the moment what will be implemented for saved game features and saving at checkpoints.
2. Artificial Intelligence(tbd)
3. Art(tbd)
4. Level Design(tbd)
5. Scripting & Documentation
  * For scripting we will be using C# implementing features of the Unity libraries. We will try to maintain a standard documentation process blending writing/documenting styles of the team so that it seems the documentation is presented in a singular voice.