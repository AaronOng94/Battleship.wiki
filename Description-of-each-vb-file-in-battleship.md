#Description of vb files#
##src##
**AIHardPlayer.vb** - An automated AI player with hard difficulty.  
**AIMediumPlayer.vb** - An automated AI player with medium difficulty.  
**AIOption.vb** - Enumeration containing different AI levels.  
**DeploymentController.vb** - Controls every actions of the player during deployment stage.  
**DiscoveryController.vb** - Handles every phase of the battle.  
**EndingGameController.vb** - Manages game ending interactions.  
**GameController.vb** - Controls the game, manage user input, and displaying current game state.  
**GameLogic.vb** - Starts battleship graphical user interface.  
**GameResources.vb** - Loads in-game resources into the game.  
**GameState.vb** - Enumeration containing different game play state, and is used to control actions as well as the displayed view.  
**HighScoreController.vb** - Controls display and collection of high score data.  
**MenuController.vb** - Handles interfaces and user interactions from menus in the game which include main menu, game menu, and settings menu.  
**UtilityFunctions.vb** - Handles interfaces and interactions with the Mouse.   
###Model###
**AIPlayer.vb** - An automated AI player with easy difficulty.  
**AttackResult.vb** - Gives the result of the attack after a shot is made.  
**BattleShipsGame.vb** - Adds 2 players into the game, followed by ensuring both player ships are deployed before starting the game, then allowing players to shoot as well as swap turns, and also check if all player ships are destroyed.  
**Direction.vb** - Enumeration containing ship orientation.  
**ISeaGrid.vb** - Read only interface of a grid that allow each player to view and attack opponent's grid.  
**Player.vb** - Contains its own player grid, able to see opponent's grid, check if ships are deployed or destroyed, as well as enable a player to attack.  
**ResultOfAttack.vb** - Enumerations containing different attack results.  
**SeaGrid.vb** - Indicates the grid of deployed ships.  
**SeaGridAdapter.vb** - Changes the grid into a sea grid view.  
**Ship.vb** - Contains details of a ship, including its ship name, size, number of hits taken, and location. It is also able to add or remove tiles, calculate hits taken, and check if it is deployed or destroyed.  
**ShipName.vb** - Enumeration containing names of all the ships in the game.  
**Tile.vb** - Contains its own position on the grid, able to check if there is a ship on itself, and check if it has been shot before.  
**TileView.vb** -  Enumeration containing different tile view.  