## Narrative Structure

In the 1980 game, there is no clear plot or background narrative. There's three brief cutscenes after a certain number of completed levels, known as [coffee breaks](https://github.com/LaraGuevara/Pac-Man/wiki/Design#events), however these are short and mostly humorous instead of holding an actual storyline. It is to note that these cutscenes imply that the ghost enemies are not actually ghosts, their appearance present in games being showcased as a kind of "cloak" or "diguise," with [Blinky's](https://github.com/LaraGuevara/Pac-Man/wiki/Design#non-player-characters) appearance beneath it revealed in the third coffee break.

![Image of the third "coffee break" with Blinky dragging the ghost disguise.](https://static.wikia.nocookie.net/pacman/images/1/15/PMCB6.jpeg/revision/latest/scale-to-width-down/1000?cb=20191009190245)

## Level Analysis
All the levels feature the four enemy ghosts attempting to hunt down Pac-Man. While later, additional Pac-Man games feature more variations of mazes, the original arcade game only featured one maze:

![The maze featured in Pac-Man before the level begins.](https://static.wikia.nocookie.net/pacman/images/0/00/Pac-Man.png/revision/latest?cb=20131228020207)

Despite this, each level does increase in difficulty in different ways:
* The ghosts' speed increases, making them harder to dodge.
* The effect after consuming a Power-Pellet lasts for shorter periods of time.
* Power-Pellets eventually disappear, never giving the player the ability to be momentarily safe from the ghosts.

There's a total of 256 levels in Pac-Man- the 256th level is unbeatable however. This is due to an integer overflow that causes the right side of the screen/maze to not load correctly:

![Image of Pac-Man's 256th unbeatable level with the right side of the maze glitched.](https://static.wikia.nocookie.net/pacman/images/6/6f/PACMAN_lastLevel_01.jpg/revision/latest?cb=20130430135113)

### Level 1

**Special items that appear in the maze:**

| Item          |  Image        |  Points       |
| ------------- | ------------- | ------------- |
| Cherry        | <img src="https://cdn.wikimg.net/en/strategywiki/images/thumb/2/28/PacCherry.jpg/32px-PacCherry.jpg" width="20" height="20"> | 100           |

***

### Level 2

**Special items that appear in the maze:**

| Item          |  Image        |  Points       |
| ------------- | ------------- | ------------- |
| Strawberry    | <img src="https://cdn.wikimg.net/en/strategywiki/images/thumb/4/45/PacStrawberry.jpg/32px-PacStrawberry.jpg" width="20" height="20"> | 300           |

***


## Gameplay
The gameplay consists in the player controlling Pac-Man through the level's maze, avoiding the enemy ghosts while consuming dots that are within the maze. Once all the dots are consumed, the level is beat and the player can continue onto the next one, completing as many levels as possible before losing all their lives. 

***

### Room Objects

Since Pac-Man is set within a maze, the maze's walls are the main room object present in the game so that the player and the ghosts don't go through the walls. There's also a type of "door" stopping the player's entry into the "ghost room," which is where the ghost enemies go after being eaten to regenerate. There are also two "side doors" at either side of the maze that loops back to the other side of the maze- that is to say, if you leave through the left side door, you'll re-enter the screen through the right side door.

![Picture of the game's ghost room.](https://static.wikia.nocookie.net/pacman/images/d/d5/Ghosthome.jpg/revision/latest?cb=20120427000635)

***

### Lives and Scoring

The game continues through each level until Pac-Man loses all his lives. Lives are lost when Pac-Man is caught by any of the ghost enemies. At the start of the game, the player starts with three lives. If 10.000 points are collected, an extra life is earned, however the arcade machine could be altered to change the value for the extra life or disable it entirely.

Each collected or "consumed" item in the maze makes the player earn a specific value of points. It is important to note that some items in this list are level specific (that's to say, they don't appear in all of the levels). Additionally, the "consumed ghost" points, have to be consecutive, in a streak-like matter. The following table shows the earned points of each item:

| **Item**            | **Image**                            | **Points**    |
| --- | --- | --- |
| Dots                |                                      | 10            |
| Power-Pellet        |                                      | 50            |
| 1st consumed ghost  | <img src="https://static.wikia.nocookie.net/pacman/images/5/56/Vulnerable-ghost.png/revision/latest?cb=20181106204925" width="20" height="20">  | 200           |
| 2nd consumed ghost  | <img src="https://static.wikia.nocookie.net/pacman/images/5/56/Vulnerable-ghost.png/revision/latest?cb=20181106204925" width="20" height="20">  | 400           |
| 3rd consumed ghost  | <img src="https://static.wikia.nocookie.net/pacman/images/5/56/Vulnerable-ghost.png/revision/latest?cb=20181106204925" width="20" height="20">  | 800           |
| 4th consumed ghost  | <img src="https://static.wikia.nocookie.net/pacman/images/5/56/Vulnerable-ghost.png/revision/latest?cb=20181106204925" width="20" height="20">  | 1600          |
| Cherry              | <img src="https://cdn.wikimg.net/en/strategywiki/images/thumb/2/28/PacCherry.jpg/32px-PacCherry.jpg" width="20" height="20">  | 100           |
| Strawberry          | <img src="https://cdn.wikimg.net/en/strategywiki/images/thumb/4/45/PacStrawberry.jpg/32px-PacStrawberry.jpg" width="20" height="20">  | 300           |
| Orange              | <img src="https://cdn.wikimg.net/en/strategywiki/images/thumb/1/1b/PacOrange.jpg/32px-PacOrange.jpg" width="20" height="20">  | 500           |
| Apple               | <img src="https://cdn.wikimg.net/en/strategywiki/images/thumb/7/74/PacApple.jpg/32px-PacApple.jpg" width="20" height="20">  | 700           |
| Melon               | <img src="https://cdn.wikimg.net/en/strategywiki/images/thumb/2/25/PacMelon.jpg/32px-PacMelon.jpg" width="20" height="20">  | 1000          |
| Galaxian Flagship   | <img src="https://cdn.wikimg.net/en/strategywiki/images/thumb/9/99/PacGalboss.jpg/32px-PacGalboss.jpg" width="20" height="20">  | 2000          |
| Bell                | <img src="https://cdn.wikimg.net/en/strategywiki/images/thumb/1/1c/PacBell.jpg/32px-PacBell.jpg" width="20" height="20">  | 3000          |
| Key                 | <img src="https://cdn.wikimg.net/en/strategywiki/images/thumb/a/ad/PacKey.jpg/32px-PacKey.jpg" width="20" height="20">  | 5000          |


***

### Power-ups
With the appearance of larger dots, Power-Pellets appear near the maze's corners. Along with awarding the player with more points, Power-Pellets function as a power-up, granting the player a limited time ability that allows Pac-Man to consume the enemy ghosts which, if done, awards additional points for each ghost consumed. The ghosts' sprites change while they are able to be consumed by Pac-Man. 

![Pac-Man after consuming a Power-Pellet, chasing down a ghost.](https://www.giantbomb.com/a/uploads/scale_small/0/118/327526-pacmanpowerpellet.jpg)


***

### Events
After a certain number of levels are played, there are "intermitions" reffered to as "coffee breaks" that serve as comedic cutscenes. There are three of these, appearing after level two, five and nine, respectively. After that, since the player can keep playing levels beyond these, the third cutscene will repeat several times.
![Image of the "coffee break" cutscene that plays after completing level two.](https://static.wikia.nocookie.net/pacman/images/2/21/PMCB1.jpeg/revision/latest?cb=20191001123345)


***

### Player Character
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/1/1a/Original_PacMan.svg/220px-Original_PacMan.svg.png" width="50" height="50"> **Pac-Man:** Pac-Man is the titular character and the one controlled by the player. The player moves Pac-Man through the level maze, consuming dots and avoiding the ghost enemies attempting to hunt them down. Pac-Man moves slower when consuming dots compared to when he's not.


***

### Non-player Characters
The only characters in-game besides Pac-Man are the enemy ghosts that attempt to chase Pac-Man down. Each ghost has a different method of trying to catch Pac-Man, using a unique artificial intelligence (AI). Listed with both their names and nicknames, they are:

<img src="https://www.giantbomb.com/a/uploads/scale_small/8/87790/2469740-blinky.png" width="50" height="50"> 1. **Shadow/Blinky:** the red ghost enemy. This ghost will try to tail Pac-Man. Blinky patrols the top-right corner of the maze and is the fastest of the ghosts, speeding up when there's only a few dots left for the player to consume.

<img src="https://www.giantbomb.com/a/uploads/scale_small/8/87790/2469744-pinky.png" width="50" height="50"> 2. **Speedy/Pinky:** the pink ghost enemy. This ghost will try to ambush Pac-Man, moving parallel to the player and trying to move towards where the player is going to, four grids ahead of Pac-Man. Pinky patrols the top-left corner.

<img src="https://www.giantbomb.com/a/uploads/scale_small/8/87790/2469741-inky.png" width="50" height="50"> 3. **Bashful/Inky:** the (light) blue ghost enemy. This ghost will "work with" Pinky, trying to position Pac-Man within itself and Pinky to trap the player. Inky patrols the bottom-right corner.

<img src="https://www.giantbomb.com/a/uploads/scale_small/8/87790/2469743-orange.png" width="50" height="50"> 4. **Pokey/Clyde:** the orange ghost enemy. This ghost will switch between chasing Pac-Man when far away from him (8 grids or more) and running away from him when close (less than 8 grids). Clyde patrols the bottom-left corner and is considered the most unpredictable of the ghosts.

## Controls
There's two main control inputs. In the arcade machine these would be:
1. **Start buttons:** a standard start game button with an option beneath it for two players.
2. **Joystick:** a four-way joystick to control Pac-Man's direction. The player can hold down the joystick in the desired direction and Pac-Man will head in said direction when possible within the maze. 

![Pac-Man arcade machine controls.](https://arcadespecialties.com/wp-content/uploads/2016/09/original-pacman-video-arcade-game-for-sale-80s-1024x508.jpg)