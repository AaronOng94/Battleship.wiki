**AIHardPlayer.vb** - class file of an automated AI player with hard difficulty.  
**AIMediumPlayer.vb** - class file of an automated AI player with medium difficulty.  
**AIOption.vb** - enumeration file containing different AI levels.  
**AIPlayer.vb** - class file of an automated AI player with easy difficulty.  
**AttackResult.vb** - class file that gives the result of the attack after a shot is made.  
**BattleShipsGame.vb** - class file that add 2 players into the game, followed by ensuring both player ships are deployed before starting the game, followed by allowing players to shoot as well as swap turns, and also check if all player ships are destroyed.  
**Direction.vb** - enumeration file containing ship orientation.  
**ISeaGrid.vb** - read only interface file of a grid that allow each player to view and attack opponent's grid.  
**Player.vb** - class file that has its own player grid, and is able to see opponent's grid. It could also check whether ship are deployed, or if ships are destroyed, as well as enable a player to attack.  
**ResultOfAttack.vb** - enumeration file containing different attack results.  
**SeaGrid.vb** - class file that indicate the grid of deployed ships.  
**SeaGridAdapter.vb** - class file that changes the grid into a sea grid view.  
**Ship.vb** - class file containing details of a ship, including its ship name, size, number of hits taken, and location. It is also able to add or remove tiles, calculate hits taken, and check if it is deployed or destroyed.  
**ShipName.vb** - enumeration file containing names of all the ships in the game.  
**Tile.vb** - class file that knows its position on the grid, able to check if there is a ship on itself and check if it has been shot before.  
**TileView.vb** -  enumeration file containing different tile view.  
**DeploymentController.vb** -  
**DiscoveryController.vb** -  
**EndingGameController.vb** -  
**GameController.vb** -  
**GameLogic.vb** -  
**GameResources.vb** -  
**GameState.vb** -  
**HighScoreController.vb** -  
**MenuController.vb** -  
**UtilityFunctions.vb** -  