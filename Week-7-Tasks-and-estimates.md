## Identified bugs:  
  
1. During setup, grid interactions are off by 3 squares on the y axis and clicking  
above the game grid allows access to the top squares.  

2. Sometimes clicking the buttons above the grid will cause grid events instead of  
button events.  
  
3. Buttons on the placement screen do not communicate what they do.  
  
4. During game 'shots' increases if you click a square you have already hit.  
  
5. Cannot save High Score  
  
6. AI difficulty is set to hard for all options  
  
7. It is hard to tell where a ship is supposed to go during placement.  

## Tasks:  

### Fix setup grid   
	On the setup screen ships are deployed 3 squares below the square the user  
	clicks.	Find the values that determine the bounds of the setup grid. They  
	might be in DeploymentController.  
	Change them so they match the grid displayed on screen.  
This should address bugs 1 and 2  
	estimated 3 hour  
	  
	Mobin  
	  
### Make squares change color before ship is placed during deployment  
	Show the silhouette of the selected ship below the player's cursor, to  
	indicate where the ship will be placed when the player clicks.  
	See commented code in DeploymentController.  
This should address bug 7  
	estimated 2 hour  
	  
	Nomira  
	  
### Label the buttons on the deployment screen     
	This will make it clear what the buttons do.    
	See commented code in DeploymentController  
This should address bug 3  
	estimated 1 hour  
	  
	Nomira  
	  
### Fix 'Have already attacked coords' counts as shot  
	Open 'SeaGrid' go to HitTile() function.  
	Move some of the logic inside a 'else' after 'If _GameTiles(row, col).Shot'  
This should address bug 4  
	estimated 1 hour  
	  
	Francis  
	  
### Allow the player to change difficulty  
	Changing the difficulty on the main menu currently has no effect. Fix it.  
	Change code in settings menu.  
	Change code that creates ai players.  
This should address bug 6  
	estimated 2 hours  
	  
	Francis  
	  
### Allow the game to save high scores  
	High scores are reset when the game is closed. Change the program so that  
	high scores are saved to highscores.txt.  
	Call SaveScores() when a new highscore is set.  
	HighScoreController probably somewhere in ReadHighScore  
	Seems like it should go in the HighScoreController script, in the  
	ReadHighScore() function.  
This should address bug 5  
	estimated 2 hours  
	  
	Mohammed  
	  