Tasks:  
Fix setup grid  
	Find the values that determine the bounds of the setup grid.  
	Might be in DeploymentController  
	Change them so they match the grid displayed on screen.  
	estimated 3 hour  
	  
	Mobin  
	  
Make squares change color before ship is placed during deployment  
	Will allow player to see where they are placing the ship.  
	See commented code in DeploymentController  
	estimated 2 hour  
	  
	Nomira  
	  
Label the buttons on the deployment screen     
	This will make it clear what the buttons do.    
	See commented code in DeploymentController  
	estimated 1 hour  
	  
	Nomira  
	  
Fix 'Have already attacked coords' counts as shot  
	Open 'SeaGrid' go to HitTile() function.  
	Move some of the logic inside a 'else' after 'If _GameTiles(row, col).Shot'  
	estimated 1 hour  
	  
	Francis  
	  
Allow the player to change difficulty  
	Change code in settings menu.  
	Change code that creates ai players.  
	estimated 2 hours  
	  
	Francis  
	  
Allow the game to save high scores  
	Call SaveScores() when a new highscore is set.  
	HighScoreController probably somewhere in ReadHighScore  
	Seems like it should go in the HighScoreController script, in the  
	ReadHighScore() function.  
	estimated 2 hours  
	  
	Mohammed  
	  