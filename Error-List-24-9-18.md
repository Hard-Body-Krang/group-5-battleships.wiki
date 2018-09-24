# Intro 

This is a list of compiler errors that appear when I try to compile the current project files. I've grouped them by the file that generates the error, and the error code. Each line is the error description, followed by the line number.  
More bugs might appear as we fix these, but these are the errors I see right now.  

# Sea Grid.cs  
## Error Code CS0103
The name '_Ships' does not exist in the current context	 	59  
The name 'Width' does not exist in the current context	 	74  
The name 'Height' does not exist in the current context	 	76  
The name '_GameTiles' does not exist in the current context	 	77  
The name '_Ships' does not exist in the current context	 	82  
The name '_Ships' does not exist in the current context	 	93  
The name 'AddShip' does not exist in the current context	 	95  
The name 'Width' does not exist in the current context	 	126  
The name 'Height' does not exist in the current context	 	128  
The name '_GameTiles' does not exist in the current context	 	132  
The name 'Changed' does not exist in the current context	 	145  
The name 'EventArgs' does not exist in the current context	 	145  
The name '_GameTiles' does not exist in the current context	 	160  
The name '_GameTiles' does not exist in the current context	 	166  
The name '_GameTiles' does not exist in the current context	 	168  
The name '_GameTiles' does not exist in the current context	 	173  
The name '_GameTiles' does not exist in the current context	 	174  
The name '_ShipsKilled' does not exist in the current context	 	175  
The name '_GameTiles' does not exist in the current context	 	176  
The name 'Changed' does not exist in the current context	 	183  
The name 'EventArgs' does not exist in the current context	 	183 

## Error Code CS0116
A namespace cannot directly contain members such as fields or methods	 	50  
A namespace cannot directly contain members such as fields or methods	 	57  
A namespace cannot directly contain members such as fields or methods	 	92  
A namespace cannot directly contain members such as fields or methods	 	105  
A namespace cannot directly contain members such as fields or methods	 	157  

## Error Code CS0176
Member 'Direction.LeftRight' cannot be accessed with an instance reference; qualify it with a type name instead	 	112  

## Error Code CS0246
The type or namespace name 'Dictionary<,>' could not be found (are you missing a using directive or an assembly reference?)	 	15  
The type or namespace name 'EventHandler' could not be found (are you missing a using directive or an assembly reference?)	 	22  
The type or namespace name 'Endclass' could not be found (are you missing a using directive or an assembly reference?)	 	50  
The type or namespace name 'Dictionary<,>' could not be found (are you missing a using directive or an assembly reference?)	 	70  
The type or namespace name 'InvalidOperationException' could not be found (are you missing a using directive or an assembly reference?)	 	129  
The type or namespace name 'Exception' could not be found (are you missing a using directive or an assembly reference?)	 	139  
The type or namespace name 'ApplicationException' could not be found (are you missing a using directive or an assembly reference?)	 	142  

## Error Code CS0535
'SeaGrid' does not implement interface member 'ISeaGrid.Item'	 	9  
'SeaGrid' does not implement interface member 'ISeaGrid.HitTile(int, int)'	 	9  

## Error Code CS0548
'SeaGrid.this[int, int]': property or indexer must have at least one accessor	 	47  
'<invalid-global-code>.Unknown': property or indexer must have at least one accessor	 	50  

## Error Code CS0738
'SeaGrid' does not implement interface member 'ISeaGrid.Changed'. 'SeaGrid.Changed' cannot implement 'ISeaGrid.Changed' because it does not have the matching return type of 'EventHandler'.	 	9  

## Error Code CS1520
Method must have a return type	 	70 

# DeploymentController.cs
## Error Code CS1061
'SeaGrid' does not contain a definition for 'MoveShip' and no extension method 'MoveShip' accepting a first argument of type 'SeaGrid' could be found (are you missing a using directive or an assembly reference?)	110 
