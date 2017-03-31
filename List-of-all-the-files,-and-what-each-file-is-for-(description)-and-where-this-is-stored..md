

----
\---battleships
    |   build.sh – This code will compile the program.
    |   clean.sh – This code will clean the code
    |   run.sh – To run the compiled program
    |   
|       \---Resources
    |           |   highscores.txt – all the high score will add on this document.
    |           |   SwinGame.icns – Swingame icons.
    |           |   SwinGame.ico - Swingame icons.
    |           |   
    |           +---animations
    |           |       splash.txt – This text document tells us the animation is used in this game like explosive animation
    |           |       startup.txt – This document contains all the animation which is used in splash.
    |           |       
    |           +---bundles
    |           |       FileDialog.txt – This document has information about all the bitmaps is used in the game.
    |           |       splash.txt – This document contains the information of all the resources which is used in game like bitmap, animation, font etc.
    |           |       
    |           +---fonts
    |           |       arial.ttf – Font type
    |           |       cour.ttf – font type
    |           |       ffaccess.ttf – Font type
    |           |       maven_pro_regular.ttf – Font type.
    |           |       
    |           +---images
    |           |       deploy.jpg – Image of deployment frame.
    |           |       deploy_button_hl.png - Image of deployment button bitmap. 
    |           |       deploy_dir_button_horiz.png- Image of deployment button horizontal frame.
    |           |       deploy_dir_button_vert.png - Image of deployment button vertical frame.
    |           |       deploy_play_button.png – Button to deploy the ship.
    |           |       deploy_randomize_button.png – To rest the deployment.
    |           |       discover.jpg – Ship discover image.
    |           |       explosion.png – Explosive image which is use in game.
    |           |       fdFolder.png – File directory folder image.
    |           |       FileDialog_Active.png – Image of the game frame.
    |           |       FileDialog_Background.png – Background image of game
    |           |       FileDialog_Inactive.png – Image of the game when it is inactive.
    |           |       FileDialog_Scroll.png – Image of scroll.
    |           |       FileDialog_ScrollSmall.png – Image of scroll in small size.
    |           |       loader_empty.png – Image of empty power tank in game.
    |           |       loader_full.png – Image of full power tank in game.
    |           |       main_page.jpg – Image of introductory page.
    |           |       ship_deploy_horiz_1.png – Image and deployment of ship in horizontal frame.
    |           |       ship_deploy_horiz_2.png - image and deployment of ship in horizontal frame
    |           |       ship_deploy_horiz_3.png - Image and deployment of ship in horizontal frame
    |           |       ship_deploy_horiz_4.png - Image and deployment of ship in horizontal frame
    |           |       ship_deploy_horiz_5.png - Image and deployment of ship in horizontal frame
    |           |       ship_deploy_vert_1.png - Image and deployment of ship in vertical frame
    |           |       ship_deploy_vert_2.png - Image and deployment of ship in vertical frame
    |           |       ship_deploy_vert_3.png - Image and deployment of ship in vertical frame
    |           |       ship_deploy_vert_4.png - Image and deployment of ship in vertical frame
    |           |       ship_deploy_vert_5.png – Image and deployment of ship in vertical frame
    |           |       Swinburne.jpg – Swinburne image in jpeg 
    |           |       SwinGameAni.jpg – Swingame animation image in jpeg
    |           |       SwinGameAni.png – Swinburne game animation image in png
    |           |       
    |           +---panels
    |           |       FileDialog.txt – This document contains the data of bitmap and other animation which is going to use when the game start and what kind of option the game will show at what ratio.
    |           |       
    |           \---sounds
    |                   error.wav – Error sound track when something wrong happen.
    |                   hit.wav – Hit sound when you hit another player
    |                   horrordrone.mp3 – Sound track of a drone coming by.
    |                   lose.wav – Track play when player lose.
    |                   sink.wav – Sound play when player ship sink
    |                   SwinGameStart.ogg – Sound of swingame
    |                   SwinGameStart.wav – Spound of swingame start.
    |                   watershot.wav – Sound of watershot.
    |                   winner.wav – Sound hit when player win.
    |                   
    +---lib
    |   |   cygpath - .exe file
    |   |   SwinGame.dll – swin code.
    |   |   SwinGame.dll.mdb swin code.
    |   |   
    |   +---godly
    |   |       libSGSDK.dylib – Developer tool for windows.
    |   |       
    |   +---mac
    |   |       libSGSDK.dylib - Developer tool for mac.
    |   |       
    |   +---sdl13
    |   |       libSGSDK.dylib – Developer tool for Linux.
    |   |       
    |   \---win
    |           jpeg.dll – Dynamic link library
    |           libfreetype-6.dll – Dynamic link library
    |           libogg-0.dll – Dynamic link library
    |           libpng12-0.dll – Dynamic link library
    |           libpng13.dll – Dynamic link library
    |           libtiff-3.dll – Dynamic link library
    |           libvorbis-0.dll – Dynamic link library
    |           libvorbisfile-3.dll – Dynamic link library
    |           mikmod.dll – Dynamic link library
    |           ogg.dll – Dynamic link library
    |           SDL.dll – Dynamic link library
    |           SDL_gfx.dll – Dynamic link library
    |           SDL_image.dll – Dynamic link library
    |           SDL_mixer.dll – Dynamic link library
    |           SDL_net.dll – Dynamic link library
    |           SDL_ttf.dll – Dynamic link library
    |           SGSDK.dll– Dynamic link library
    |           smpeg.dll – Dynamic link library
    |           zlib1.dll – Dynamic link library
    |           
  
+---src
    |   |   DeploymentController.vb – This code help to control the interface and actions of players.
    |   |   DiscoveryController.vb – This code handle the battle phase of the game.
    |   |   EndingGameController.vb – This code handle the ending phase of the game.
    |   |   GameController.vb – This code help to control the interface of the game and manage all the input which entering by the player and display it in screen.
    |   |   GameLogic.vb – this code opens the game window with animations and the sound.
    |   |   GameResources.vb – This code fetch all the resources is used in the game weather it is sound , image or any kind of animations.
    |   |   GameState.vb – This code help player to know at what stage their game is.
    |   |   HighScoreController.vb – This code mange the high score and put it in top and overwrite it if someone hit more than previous point in the document file.
    |   |   MenuController.vb – This code handle the game menu.
    |   |   UtilityFunctions.vb – This source contains all the source and the functions which is done in this game like moving ship weather it is large or small etc.
    |   |   
    |   \---Model
    |           AIHardPlayer.vb – By this code the game will understand the direction of ship and from where it is going to be attacked.
    |           AIMediumPlayer.vb -  This code will try to find the ship and try to destroy it.
    |           AIOption.vb – This code contains different level of game.
    |           AIPlayer.vb – This code understands what kind of player it is and randomly cause the ship and try to shoot it.
    |           AttackResult.vb – This code will give us the result that the ship has been shoot or not.
    |           BattleShipsGame.vb – This code contains the code which link two players with the game and manage the deployment of the ship.
    |           Direction.vb – This code contains the source which is used to move the ship in the direction player want to.
    |           ISeaGrid.vb – This code allow player to attack each other grid.
    |           Player.vb – This source of code will also to the grid and check all other players ship is deployed or not.
    |           ResultOfAttack.vb – This code will show the player of the result of ther attack on each other and what kind of damage occur it is hit, miss, destroyed, short already.
    |           SeaGrid.vb – This code is generated the frame on which ships are deployed.
    |           SeaGridAdapter.vb – This code allows to change the grid view.
    |           Ship.vb – This code contains the ship itself data which shows in the game weather it is hit or destroyed etc.
    |           ShipName.vb – This code contain the ships name like tug, submarine, destroyer, battleship etc.
    |           Tile.vb – This code tells the grid position of the ship and is it shot before.
    |           TileView.vb – the information of the tile available




END
