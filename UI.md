## Menu Workflow

Before a credit is inserted into the arcade machine, the game has an idle screen serving as an instruction screen. This screen first displays the four enemy ghosts with their image, name and nickname. It gives the potential player the score value for both dots and Power-Pellets with an image to distinguish the two before showing a small animation to showcase the power-up ability of the Power-Pellets. This animation showcases Pac-Man being chased by the four ghosts before eating a Power-Pellet and turning to eat the four ghosts, showing the score value for a ghost eating streak. If there's a highscore on the machine, it would be displayed in the top-center of the screen.

![Pac-Man "idle screen" before inserting a credit.](https://www.vgmpf.com/Wiki/images/9/93/Pac-Man_-_ARC_-_Demo.png)

When a credit is inserted, the value displaying "CREDIT" changes from 0 to 1 and the screen changes to verify the number of players and informs the player the needed score for a "bonus Pac-Man" or extra life. This screen remains until the player presses the start button on the machine which the screen prompts the player to do with the text "PUSH START BUTTON."

![Screen before pressing the start button after inserting a credit.](https://www.vgmpf.com/Wiki/images/e/eb/Pac-Man_-_ARC_-_Credit.png)

After the start button is pressed, the game begins and from this moment onwards the game progresses level by level as the player beats them, only pausing when the player loses a life and for the "coffee break" cutscenes. The game ends once the player loses all their lives, making the game display a game over screen and the "CREDIT" value to go back to 0. 

![Game over screen.](https://www.gamesdatabase.org/Media/SYSTEM/Arcade/GameOver/big/Pac-Man_-_1981_-_Hack.jpg)

After the game over screen is displayed, the screen returns to the idle screen until another credit is inserted and therefore a new game begins. If a new high score is reached, the value will change to display it.

Taking all of this into account, the menu workflow map would look like this:

![menuworkflowpacman](https://github.com/LaraGuevara/Pac-Man/assets/159762558/06c4b5f1-b3cb-447c-83ce-dc1490087e01)

## HUD Analysis

* **1UP/Score:** Located in the top-left corner and labeled with the text "1UP", this showcases the points collected by the player. It is important to note that if two players were playing a similar value labeled "2UP" would be visible in the top-right corner for the second player's score.
* **High Score:** Located in the top-center of the screen and labeled with the text "HIGH SCORE", this showcases the high score of the arcade machine the game would be being played on.
* **Lives:** Located in the bottom-left corner, the icons of Pac-Man represent the player's remaining lives.
* **Items:** Located in the bottom-right corner, the icons of the items showcase the fruits or items collected by the player.

![Screen during the game.](https://www.vgmpf.com/Wiki/images/3/3e/Pac-Man_-_ARC_-_Playing.png)

## UI Sprite Sheets
Click [here](https://github.com/LaraGuevara/Pac-Man/tree/main/UI_sprites) to access all UI sprites.