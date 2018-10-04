# Src files
## DeploymentController.vb
This handles the player actions during the deployment phase of the game. It contains four

* HandleDeploymentInput: determines what actions to do based on player input
* DoDeployClick: Determines where to deploy ships based on the mouse location
* DrawDeployment: Draws the ships to the board
* GetShipMouseIsOver: determines which type of ship the player has selected for placement
## DiscoverController.vb
This handles the player actions during the discovery part of the game, the phase of the game where players guess the location of the other players ships. it contains 3 functions

* HandleDiscoveryInput: Determines actions to do based on player input
* DoAttack: Determines where the player has clicked and 'attacks' that location
* DrawDiscovery: Draws the game during the attack phase updating what has been hit, missed and scores on the screen
## EndingGameController.vb
This handle the player input on the end of game screen. It contains 2 functions

* DrawEndOfGame: draw the end of the game screen and show win/lose state
* HandleEndOfGameInput: Handle the player's input during ending the game
## GameController.vb
This handles the control of the game, management of user input and display of the current state of the game.

* StartGame: Create a new game with AI player
* EndGame: stop listening to the old game after the new one is started
* GridChanged: Redraw the game grids with any changes
* PlayHitSequence: Display the changes on the grid whenever player hits the sequence
* PlayMissSequence: Display the changes on the grid whenever player misses the sequence
* AttackCompleted: display a messesge and play sound after player takes turn
* EndDeployment: Complete the deployment phase of the game and turn back to the battle mode
* Attack: get the player attack to the indicated row and collumn
* AIAttack: get AI attack to the indicated row and collumn
* CheckAttackResult: check the outputs of the attacks
* HandleUserInput: Check the key and mouser input to display the state of the game
* DrawScreen: draw the current state of the game
* AddNewState: Move the game to a new state
* SwitchState: end the cuurent state and add a new one
* EndCurrentState: ends the current state and return to the previous state
* SetDifficulty: Set the difficulty level of the AI player.
## GameLogic.vb
This presents the logics and the screen size of the game

## GameResources.vb
This handles all the resource for the game play, including fonts, images, sounds and music

* LoadFonts: load the text font to the screen
* LoadImages: load the images to the screen
* LoadSounds: load the sound to the screen
* LoadMusic: load the music to the screen
* GameFont: get the game font from the resources
* GameImage: get the image from the resources
* GameSound: get the game sound font from the resources
* GameMusic: get the music font from the resources
* LoadResources: stores all the Game Meida Resources
* ShowLoadingScreen: display the screen with all Game Media Reources
* PlaySwinGameIntro: Display the intro for the users
* ShowMessage: Display the messege to the screen
* EndLoadingScreen: Exit the screen.
## GameState.vb
This handles the state of the Battleships game play to control the actions and the player's display.

## HighScoreController.vb
This handles the display and collection of the high score data.

* LoadScores: loads the scores from the highscore text file
* SaveScores: saves the scores to the highscore text file
* DrawHighScores: show high score to the screen
* HandleHighScoreInput: handle the user input during saving the high score
* ReadHighScore: show the user's name for the high score
## MenuController.vb
This handles the drawing and user interactionss with three menus, including the main menu, the game menu and the setting menu.

* HandleMainMenu: handle the processing of the main menu when user inputs
* HandleSetupMenuInput: handle the processing of the main menu when user inputs
* HandleGameMenuInput: handle the processing of the main menu when user inputs
* DrawMainMenu: Draw main menu to the screen
* DrawGameMenu: Draw game menu to the screen
* DrawSettings: Draw setting menu to the screen
* DrawButtons: Draw buttons associated to the screen
* IsMouseOverButton: Check whether the mouse is over one of buttons in the main menu
* IsMouseOverMenu: Check whether the mouse is over one of menus in the main menu
* PerformMenuAction: perform the associacated action
* PerformMainMenuAction: perform the main menu
* PerformSetupMenuAction: perform the setting menu
* PerformGameMenuAction: perform the game menu]
## UtilityFunctions.vb
This handles 5 utility methods of drawing and interacting with the Mouse

* IsMouseInRectangle: Determine whether the mouse button is in a given retangle
* DrawField: Method to draw a large field with the gird and the player's ships
* DrawSmallField: Method to draw a small field showing the attacks made and the locations of ships
* DrawCustomField: Method to draw the player's grid and ships
* DrawMessenger: Method to draw a messenger to the screen
* DrawBackground: Method to draw a background to the screen
# Resources files
## animations
* includes splash.txt and starup.txt, which are Swin Game splash screen Animation for the game.
## bundles
* includes FileDiaLog.txt and splash.txt, which are abstract images, font, sound and panel.
## fonts
* includes arial.ttt, cour.ttt, ffaccess.ttt and maven_pro_regular.ttt, which are text fonts for the Game
## images
* contains nearly 40 images which are in png, to load the game.
## sounds
* contains 10 sound track (background sound and animation sound)
## SwinGame.icns
* Swin Game startup
## SwinGame.ico
* Swingame icon
## highscores.txt
* text file to store database of high scorers.