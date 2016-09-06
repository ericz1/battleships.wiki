List of all files with descriptions, on wiki

## LIST OF FILES

* DeploymentController.vb - The DeploymentController controls the players actions
* DiscoveryController.vb - The battle phase is handled by the DiscoveryController.
* EndingGameController.vb - This file is responsible for managing the interactions at the end of a game.
* GameController.vb - This file is responsible for controlling the game, managing user input, and displaying the current state of the game.
* GameLogic.vb - Opens the game window  
* GameResources.vb -  Loads the resources for the game
* GameState.vb - This file represents the state of the game play, and is used to control the actions and view displayed to the player.
* HighScoreController.vb - Controls displaying and collecting high score data. 
* MenuController.vb - The menu controller handles the drawing and user interactions from the menus in the game. These include the main menu, game menu and the settings menu.
* UtilityFunctions.vb - This includes a number of utility methods for drawing and interacting with the Mouse.

## Model

* AIHardPlayer.vb - AIHardPlayer is a type of player. This is for hard difficulty
* AIMediumPlayer.vb - AIMediumPlayer is a type of player. This is for medium difficulty
* AIOption.vb - The different AI levels.
* AIPlayer.vb - The AIPlayer is a type of player. It can readomly deploy ships, it also has the functionality to generate coordinates and shoot at tiles
* AttackResult.vb - AttackResult gives the result after a shot has been made.
* BattleShipsGame.vb - The BattleShipsGame controls a big part of the game. It will add the two players to the game and make sure that both players ships are all deployed before starting the game. It also allows players to shoot and swap turns between player. It will also check if players are destroyed.
* Direction.vb - The direction the ship can be oriented.
* ISeaGrid.vb - The ISeaGrid defines the read only interface of a Grid. This allows each player to see and attack their opponents grid.
* Player.vb - Player has its own _PlayerGrid, and can see an _EnemyGrid, it can also check if all ships are deployed and if all ships are detroyed. A Player can also attach.
* ResultOfAttack.vb - The result of an attack.
* SeaGrid.vb - The SeaGrid is the grid upon which the ships are deployed.
* SeaGridAdapter.vb - The SeaGridAdapter allows for the change in a sea grid view. Whenever a ship is presented it changes the view into a sea tile instead of a ship tile. 
* Ship.vb -  A Ship has all the details about itself. For example the shipname, size, number of hits taken and the location. Its able to add tiles, remove, hits taken and if its deployed and destroyed.
* ShipName.vb - The names of all of the ships in the game. 
* Tile.vb - Tile knows its location on the grid, if it is a ship and if it has been shot before
* TileView.vb - The values that are visable for a given tile.

## SOUNDS

* error.wav - This is an error audio file
* hit.wav - This is audio for a hit
* horrordrone.mp3 - This is background music audio
* lose.wav - This is audio for when you lose
* sink.wav - This is audio for when a ship sinks
* SwinGameStart.ogg - This is the Swingame startup audio ogg file
* SwinGameStart.wav - This is the Swingame startup audio wav file
* watershot.wav - This is audio for a watershot
* winner.wav - This audio for when you win

## IMAGES

* deploy.jpg - the main screen when deploying
* deploy_button_hl.png
* deploy_dir_button_horiz.png
* deploy_dir_button_vert.png
* deploy_play_button.png
* deploy_randomize_button.png
* discover.jpg
* explosion.png
* fdFile.png
* fdFolder.png
* FileDialog_Active.png
* FileDialog_Background.png
* FileDialog_Inactive.png
* FileDialog_Scroll.png
* FileDialog_ScrollSmall.png
* loader_empty.png
* loader_full.png
* main_page.jpg - Main title screen 
* ship_deploy_horiz_1.png
* ship_deploy_horiz_2.png
* ship_deploy_horiz_3.png
* ship_deploy_horiz_4.png
* ship_deploy_horiz_5.png
* ship_deploy_vert_1.png
* ship_deploy_vert_2.png
* ship_deploy_vert_3.png
* ship_deploy_vert_4.png
* ship_deploy_vert_5.png
* splash.png - splash animation 
* SplashBack.png
* Swinburne.jpg
* SwinGameAni.jpg - SwinGame logo animation
* SwinGameAni.png - SwinGame logo animation

## FONTS

* arial.ttf
* cour.ttf
* ffaccess.ttf
* filenames.txt
* maven_pro_regular.ttf

## BUNDLES

* FileDialog.txt - 32x32 images for files and folders
* splash.txt - This loads all of the resourced used by the splash screen

## ANIMATIONS

* splash.txt - This animation file contains the splash and explosion animation
* startup.txt - This animation file contains the SwinGame splash screen

## PANELS

* FileDialog.txt - Load bitmaps for the panel

## RESOURCES MAIN FOLDER

* highscores.txt - text file that stores high score names
* SwinGame.icns
* SwinGame.ico

## LIB FOLDER

* Holds the SwinGames library files

## BATTLESHIPS MAIN FOLDER

* build.sh - This filwee builds the program
* clean.sh - 
* contributors.txt
* out.log
* README.md
* run.sh - This file runs the program

