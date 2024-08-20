    ## Game specifications

    In its final state, this game must meet the following requirements. 

    1. Assets:
    - Here, the Textures and Animations that will be used to render entities along with the Fonts are going to be denoted as "Assets".
    - Assets are loaded once at the beginning of the program and stored in the Assets class, which is stored by the GameEngine class.
    - All Assets are defined in a specific file, with the syntax defined below.

    2. Note:
    - All entity positions denote the center of their rectangular sprite. It also denotes the center or the bounding box, if it has one.

    3. Player:
    - The player Entity in the game is represented by Garfield, which has several different Animation: Stand, Run, and Air.
    - The player moves with the following controls: \
    Left: Q key, Right: D key, Jump Z key, Shoot Space key. This last is for an AZERY keyboard but the implementation should be done in order to have the same physical key for any keyboard configurations, for example "WASD" for an QWERTY keyboard. 
    - The player can move left, move right, or shoot at any time during the game. This mean the player can move right/left or shoot while in the air.
    - The player can onlu jump if it is currently standig on a tile.
    - If the jump key is held, the player should not continously jump, but instead should only jump once per button pres. If the player lets go of the jump key mid-jump, it should stat falling back down immediately.
    - Bullets shot by the player travel in the direction the player is facing
    - The player collides with "Tile" entities in the level and can not move through them. The player land on a Tile entity and stand in place if it falls on it from above.
    - The player does not collide with "Dec" entities in the level.
    - If the player falls below the bottom of the screen, they respawn at the start.
    - The player should have a Gravity component with constantly accelerates it downward on the screen until it collides with a tile.
    - The player has a maximum speed specified in the Level file which it should not exceed in eiter x or y direction.
    - The player will be given a CBoundingBox of a size specidied in the level file
    - The player's sprite and bounding box are centered on the player's position.

    4. Animations:
    - Animations are implemented by storing multiple frames inside a texture
    - Anamitions can be repeating or non-repeating.
    - Any entity with a non-repeating animation should be destroyed once its Animation has ended.

    5. Decorations Entities:
    - Decoration entities are simply drawn to the screen, and do not interact with any other entities in the game in any way.
    - Decorations can be given any Animation in the game.

    6. Tiles: 
    - Tiles are Entities that define the level geometry and interact with players.
    - Tiles can be given any Animation that is defined in the Assets file.
    - Tiles will be given a CBoundingBox equal to the size of the animation.
    - Tiles have different behavior depending on which Animation they are given.

    7. Brick Tiles:
    -Brick tiles are given the 'Brick' Animation.
    - When a brick tile collides  with a bullet, or is hit by a player from below: \
        a. Its animation should change to 'Explosion' (non-repeat).\
        b. Non-repeating animation entities are destroyed when they end. \
        c. Its CBoundingBox component should be removed

    8. Question Tiles:
    - Question tiles are given the 'Question' Animation when created
    - When a Question tile is hit by a player from below, two things happen:
    a. Its Animation changes to the darker 'Question2' animation
    b. A temporary lifespan entity with the 'Coin' animation should appear for a 30 frames, 64 pixels above the location of the Question entity.

    9. Drawing:
    - The rendering system should be implementing.

    10. Extra:
    - Any special effecti can be added.
    - A special weapon should be developped.

    11. Misc:
    - The 'P' key should pause the game.
    - Pressing the 'T' key toggles drawing textures.
    - Pressing the 'C' key toggles drawing bounding boxes of entities.
    - Pressing the 'G' key toggles drawing of the grid.
    - The 'ESC' key should go back to the Main Menu, or quit if on the Main Menu.

    ## Level Creation

    Level creation should be available.

    ## Config Files

    ### Assets File Specification

    There will be three different line types in the Assets file, each of which correspond to a different type of Asset. They are as follows:

    1. Texture Asset Specification:
    Texture **N** **P** : \
    Texture Name **N**: string \
    Texture FilePath **P**: string

    2. Animation Asset Specification:
    Animation **N** **T** **F** **S**
    Animation Name **N**: string \
    Texture Name **T**: string \
    Frame Count **F**: int \
    Anime Speed **S**: int 

    3. Font Asset Specification:
    Font **N** **P**: \
    Font Name **N**: string \
    Font File Path **P**: string

    ### Level Specification File

    Game levels will be specified by a Level file, which will contain a list of entity specifications, one per line. It will also contain a single line which specifies properties of the player in that level. In this way, it will be possible to define an entire level in the data file, rather than in programming code. The syntax of the lines of the Level File are as follows.

    1. Notes 
    All (Gx,Gy) positions are given in grid coordinates. The grid cells are of size 64 by 64 pixels, and the entity should be positioned such that the bottom left corner of its texture is aligned with the bottom left corner of the given grid coordinate. The grid starts at (0,0) in the bottom left of the screen.

    2. Tile Entity Specification:
    Tile **N** **GX** **GY**: \
    Animation Name **N**:  string\
    GX Grid X pos **GX**: float\
    GY Grid Y pos **GY**: float

    3. Decoration Entity Specification:
    Dec **N** **X** **Y**: \
    Animation Name **N**: string \
    X Position **X**: float\
    Y Position **Y**: float

    4. Player Specification: 
    Player **GX** **GY** **CW** **CH** **SX** **SY** **SM** **GY** **B**: \
    Grid Pos x,y **GX**,**GY**: float, float \
    BoundingBox W/H **CW**, **CH**: float, float \
    Left/Right Speed **SX**: float \
    Jump Speed **SY**: float \
    Max Speed **SM**: float \
    Gravity **GY**: float \
    Bullet Animation **B**: string

    ## Advices
    This list is just a piece of hint on how and in which order to perform the realisation of this game.

    1. Implement the rendering system.
    2. Spawn the player
    3. Movement
    4. Spawn Bullet
    5. Overlapping
    6. Collision
    7. Collision resolution
    8. Side-Collision
    9. Movement improvments
    10. Gravity 

