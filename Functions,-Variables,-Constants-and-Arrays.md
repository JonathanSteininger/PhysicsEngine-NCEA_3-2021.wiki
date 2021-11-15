# Functions

## Html file

**window.onload** <br>
> sets maxscreensize to browser dimensions, and sets windowsize to screen dimensions.

**checkSize** <br>
> if the size of the browser was changed, variable maxscreensize will adjust to it.

**changeWindowSize** <br>
> will change winowsize variable to the width and height selected. default is the size of the browser.

**changeScreen** <br>
> toggles the end-result of the screen state from full-screen to windowed.

**startGame** <br>
> function that will start the game. setinterval  mainloop. and set the canvas size to the one set before this function ran.

**addEventListener("keyup", function (evt){** <br>
> runs the function when a key is pressed. used for movement and tying your name.

**addEventListener("mousedown", function (evt) {** <br>
> runs when mousebutton is pressed. used to detect where the player clicked for buttons

**addEventListener("mousemove", function (evt) {** <br>
> runs when the mouse is moved on the canvas. used for button hover detection

**getStoredData** <br>
> grabs data stored in winow.localStorage

**mainloop** <br>
> runs 60 times every second. runs all the code in the game

**physicsBackground** <br>
> draws the physics objects in the settings and main menu screen

**runReplay()** <br>
> plays the replay selected

**drawDeathScreen** <br>
> draws the death screen

**drawFinishScreen** <br>
> draws the finish screen

**drawReplaySelectionScreen** <br>
> draws the replay selection screen

**drawMenueScreen** <br>
> draws the menu screen

**drawSettings** <br>
> draws the settings screen

**drawPauseScreen** <br>
> draws the pause overlay

**buttons** <br>
> runs the hover and click detection for all buttons

**startReplay** <br>
> starts the replay and sets gamestate to replay

**death** <br>
> sets gamestate to death and spawns the deathsquares

**respawn** <br>
> respawns the player

**makePhysicsBackgroundObject** <br>
> makes the menu physics objects

**randomColour** <br>
> returns a random colour

**gameSetup** <br>
> sets variables for the game to their default values

**finish** <br>
> saves new data to window.localStorage and sets gamestate to "finish"

**saveReplay** <br>
> saves your replay

**nameRecorder** <br>
> records your imputs and changes a name variable

**getMousePos** <br>
> returns the mouse position on the canvas

**aX** <br>
> returns the y position in the world using the canvas y position

**aY** <br>
> returns the x position in the world using the canvas x position

**collisionsBetweenLine** <br>
> detects if 2 lines are colliding

**similtaniouseY** <br>
> returns the y of the intersection point of 2 infinit lines

**trigH** <br>
> returns the Hypotenuse of a right angle triangle

**gradientsSmooth** <br>
> returns the gradient of a line

**returnAngleFromGrad** <br>
> returns the angle from a gradient

**biggest** <br>
> returns the biggest value in an array

**smallest** <br>
> returns the smallest value in an array

**returnYIntercept** <br>
> returns the y intercept of a line

**X** <br>
> returns the x pos on the canvas from the world x pos

**Y** <br>
> returns the y pos on the canvas from the world y pos

**rotate** <br>
> returns the new point location from a distance, rotating point, and a angle

**timerColour** <br>
> returns the timer colour based

**playerColour** <br>
> returns the player colour

**drawText** <br>
> draws text on the world

**aDrawText** <br>
> draws text on the canvas

**drawImg** <br>
> draws an image on the world

**colourRect** <br>
> draws an rectangle on the canvas

**colourRect2** <br>
> draws a rectangle on the world

**drawSquare** <br>
> draws a square of any size and rotation the world

**resizeCanvas** <br>
> sets the size of the canvas to the one specified

**goFullScreen** <br>
> makes the game go into fullscreen

## RigidBody Js file

**constructor(worldx, worldy, width, height, xSpeed, ySpeed, rotSpeed, camera, friction, colour, mass, angle, bounciness, gravity, checks, borderwidth)** <br>
> Stores the variables for defining physics objects.

**physics:** <br>
> runs all the physics equations for movement and collisions.

**speedLimit:** <br>
>decreases the xSpeed if its higher than the limit

**draw:** <br>
> draws the object onto the world

**lineBounceInteraction:** <br>
> the physics calculations and collision detection between the physics object and the walls/floors

**collision:** <br>
> runs lineBounceInteraction for different arrays such as checkpoints and walls. and returns the results







***


# Variables

        //optionsbox
        var fullScreen;

        //game
        var framesPerSecond;
        var timeLimit;
        
        //player
        var player;
        var maxRotSpeed;
        var maxVerticalSpeed;
        var playerMoveSpeed;
        var playerJumpSpeed;
        var currentCheckpoint;
        
        //player controlls
        var vertical;
        var horisontal;
        var rKeyPressed;

        //replay vars
        var chosenReplayDifficulty;
        
        //data vars
        var savedReplay;
        var replayCounter;
        var difficulty;
        var gameState;
        var changeName;
        var tempNameHolder;

        //images
        var mapImage;
        var mapImageBackground;
        var skyImage;

***


# Constants

        const wUpKey;
        const sDownKey;
        const aLeftKey;
        const dRightKey;
        const upKey;
        const downKey;
        const leftKey;
        const rightKey;



***


# Arrays
        var deathBlocks = [];
        var scores = [];
        var replay = [];
        var replays = [];
        var backgroundObjects = [];
        var mapPos = [];
        var user = {};
        var cameraOffset = {};
        var screenState = [];
        var maxScreenSize;
        var windowSize;

