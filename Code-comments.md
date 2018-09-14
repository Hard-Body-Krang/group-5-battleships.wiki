_______________________________________________________________________________
TODO BUG and FIXME comments___________________________________________________;  

I'm not sure I understood this task. I was looking for comments that, ideally,  
had 'TODO', 'BUG', or 'FIXME' written on them. I didn't find any of those.  

The commented out code all looks a lot like prototype code that has been made  
redundant by newer code, but I can't be sure.  

To the best of my ability, I confirmed that comments described the coded  
behavior. Below I have noted anywhere the code might diverge from it's stated  
function and any code that has been commented out.  

DeploymentController.vb________________________________________________________  

Not sure if old redundant code or FIXME:  

118 'SwinGame.DrawText("U/D", Color.Gray, GameFont("Menu"), UP_DOWN_BUTTON_LEFT, TOP_BUTTONS_TOP)  
119 'SwinGame.DrawText("L/R", Color.White, GameFont("Menu"), LEFT_RIGHT_BUTTON_LEFT, TOP_BUTTONS_TOP)  

122 'SwinGame.DrawText("U/D", Color.White, GameFont("Menu"), UP_DOWN_BUTTON_LEFT, TOP_BUTTONS_TOP)  
123 'SwinGame.DrawText("L/R", Color.Gray, GameFont("Menu"), LEFT_RIGHT_BUTTON_LEFT, TOP_BUTTONS_TOP)  

133 '    SwinGame.FillRectangle(Color.LightBlue, SHIPS_LEFT, SHIPS_TOP + i * SHIPS_HEIGHT, SHIPS_WIDTH, SHIPS_HEIGHT)  
134 'Else  
135 '    SwinGame.FillRectangle(Color.Gray, SHIPS_LEFT, SHIPS_TOP + i * SHIPS_HEIGHT, SHIPS_WIDTH, SHIPS_HEIGHT)  

138 'SwinGame.DrawRectangle(Color.Black, SHIPS_LEFT, SHIPS_TOP + i * SHIPS_HEIGHT, SHIPS_WIDTH, SHIPS_HEIGHT)  
139 'SwinGame.DrawText(sn.ToString(), Color.Black, GameFont("Courier"), SHIPS_LEFT + TEXT_OFFSET, SHIPS_TOP + i * SHIPS_HEIGHT)  

146 'SwinGame.FillRectangle(Color.LightBlue, PLAY_BUTTON_LEFT, PLAY_BUTTON_TOP, PLAY_BUTTON_WIDTH, PLAY_BUTTON_HEIGHT)  
147 'SwinGame.DrawText("PLAY", Color.Black, GameFont("Courier"), PLAY_BUTTON_LEFT + TEXT_OFFSET, PLAY_BUTTON_TOP)  

DiscoveryController.vb_________________________________________________________  
Only has descriptive comments.  

EndingGameController.vb________________________________________________________  
Only has descriptive comments.  

GameController.vb______________________________________________________________  
Looks like FIXME/TODO code  

Switch case on 73:  
	StartGame() Only recognises AIOption.Medium and AIOption.Hard. Setting the  
	game to easy will call AIHardPlayer().  

84 'AddHandler _human.PlayerGrid.Changed, AddressOf GridChanged  

96 'RemoveHandler _human.PlayerGrid.Changed, AddressOf GridChanged  

GameLogic.vb___________________________________________________________________  
Contains Main()  
Only has descriptive comments.  

GameResources.vb_______________________________________________________________  
Looks like there's some redundant code commented out.  

Not sure about this one.  
185 ' SwinGame.DrawBitmapPart(_LoaderFull, 0, 0, fullW, 66, BG_X, BG_Y)  

This one looks like redundant code.  
192 ' SwinGame.DrawTextLines(message, Color.White, Color.Transparent, _LoadingFont, FontAlignment.AlignCenter, TX, TY, TW, TH)  

GameState.vb___________________________________________________________________  
An enum.  
Only has descriptive comments.  

HighScoreController.vb_________________________________________________________  
Only has descriptive comments.  

MenuController.vb______________________________________________________________  
Some commented out code. I think it is redundant.  

117 'SwinGame.DrawText("Main Menu", Color.White, GameFont("ArialLarge"), 50, 50)  

127 'SwinGame.DrawText("Paused", Color.White, GameFont("ArialLarge"), 50, 50)  

140 'SwinGame.DrawText("Settings", Color.White, GameFont("ArialLarge"), 50, 50)  

175 'SwinGame.FillRectangle(Color.White, btnLeft, btnTop, BUTTON_WIDTH, BUTTON_HEIGHT)  

PerformSetupMenuAction() on line 248:  
	This function controls the difficulty.  
	Each difficulty option calls SetDifficulty(AIOption.Hard).  
	
UtilityFunctions.vb____________________________________________________________  
Contains Const values used by other files.  
Some of these are probably wrong.  

Some Redundant or FIXME code commented out.  
101 'SwinGame.FillRectangle(Color.Blue, left, top, width, height)  

121 'If small Then fillColor = _SMALL_SHIP Else fillColor = _LARGE_SHIP  

AIHardPlayer.vb________________________________________________________________  
Only has descriptive comments.  

Slightly wrong comment on line 66:  
	The summary of the AIStates Enum says that there are two states.  
	The hard AI has three states.  
	The HittingShip state indicates that the ai has hit a ship a second time.  
	Based on these two hits the AI will choose it's next target.  

AIMediumPlayer.vb______________________________________________________________  

Only has descriptive comments.  
Fewer comments in this AI states Enum.  

AIPlayer.vb____________________________________________________________________  
Might be the easy AI. Parent of other AI Player scripts.  
Only has descriptive comments.  

AttackResults.vb_______________________________________________________________  
Only has descriptive comments.  

BattleShipsGame.vb_____________________________________________________________  
Only has descriptive comments.  
Handles most game events.  

Direction.vb___________________________________________________________________  
Only has descriptive comments.  
An enum describing the orientation of a ship.  

ISeaGrid.vb____________________________________________________________________  
Only has descriptive comments.  
An interface: I(nterface)SeaGrid.vb  

Player.vb______________________________________________________________________  
Only has descriptive comments.  
Covers setup and player actions.  

ResultOfAttack.vb______________________________________________________________  
Only has descriptive comments.  
Enum describing the result of an attack.  

SeaGrid.vb_____________________________________________________________________  
Only has descriptive comments.  

Ship.vb________________________________________________________________________  
Only has descriptive comments.  

Don't remember enough vb. This line is using a single '=' as a boolean  
comparison. Seems like it works though.  
121 Return Hits = Size  

ShipName.vb____________________________________________________________________  
Only has descriptive comments.  
An enum of ship names based on size.  

Tile.vb________________________________________________________________________  
Only has descriptive comments.  

TileView.vb____________________________________________________________________  
Only has descriptive coments.  
An enum that describes the apparent state of a tile.  

Conclusion and obvious errors__________________________________________________  
The settings menu will only set the difficulty to hard.  
If the settings menu actually changed the desired difficulty, the setup would  
only create a medium or hard ai player.  

During setup, grid interactions are off by 3 squares on the y axis and the top  
three lines are inaccessible  
(ships can be placed there if the positions are randomized).  