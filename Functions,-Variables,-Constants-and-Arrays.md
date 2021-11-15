# Functions

## Html file

**window.onload** <br>
> sets maxscreensize to bworser dimensions, and sets windowsize to screen dimensions.

**checksize** <br>
> if the size of the browser was changed, variable maxscreensize will adjust to it.

**changeWindowSize** <br>
> will change winowsize variable to the width and height selected. default is the size of the browser.

**changescreen** <br>
> toggles the end-result of the screen state from full-screen to windowed.

**startgame** <br>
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

**drawdeathscreen** <br>
> draws the death screen

**drawFinishScreen** <br>
> draws the finish screen

**drawReplayselectionscreen** <br>
> draws the replay selection screen

**drawMenueScreen** <br>
> draws the menu screen

**drawsettings** <br>
> draws the settings screen

**drawPauseScreen** <br>
> draws the pause overlay

**buttons** <br>
> runs the hover and click detection for all buttons

**startreplay** <br>
> starts the replay and sets gamestate to replay

**death** <br>
> sets gamestate to death and spawns the deathsquares

**respawn** <br>
> respawns the player

**makephysicsBackgroundobject** <br>
> makes the menu physics objects

**randomcolour** <br>
> returns a random colour

**gameSetup** <br>
> sets variables for the game to their default values

**finish** <br>
> saves new data to window.localStorage and sets gamestate to "finish"

**saveReplay** <br>
> saves your replay

**namerecorder** <br>
> records your imputs and changes a name variable

**getMousePos** <br>
> returns the mouse position on the canvas

**aX** <br>
> returns the y position in the world using the canvas y position

**aY** <br>
> returns the x position in the world using the canvas x position

**collisionsbetweenline** <br>
> detects if 2 lines are colliding

**similtaniouseY** <br>
> returns the y of the intersection point of 2 infinit lines

**trigH** <br>
> returns the Hypotenuse of a right angle triangle

**gradientssmooth** <br>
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

**timercolour** <br>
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

**constructor(worldx = 0, worldy = 0, width = 1, height = 1, xSpeed = 0, ySpeed = 0, rotSpeed = 0, camera = false, friction = 0.7, colour = "rgba(255,0,0,1)", mass = width * height, angle = 0, bounciness = 0.9, gravity = 9.81, checks = 10, borderwidth = 0)** <br>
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
        var screenstate = ["Fullscreen ON", "Windowed ON"];
        var fullScreen = true;
        var maxscreensize;
        var windowsize;

        //game
        var backgroundobjects = [];
        var framesPerSecond = 60;
        var timelimit = 6 * 60;
        var deathblocks = [];
        
        //player
        var player;
        var maxrotspeed = 10;
        var maxverticalspeed = 10;
        var playermovespeed = 10;
        var playerJumpSpeed = 4;
        var currentcheckpoint = 0;
        
        //player controlls
        var vertical = 0;
        var horisontal = 0;
        var rkeypressed = false;

        //replay vars
        var replay = [];
        var replays = [];
        var chosenReplay = [
          [0, 0, false]
        ];
        var chosenReplayDifficulty = "easy";
        
        //data vars
        var savedreplay = false;
        var replaycounter = 0;
        var difficulty = "easy";
        var mouse = [0, 0];
        var gamestate = "menu";
        var changename = false;
        var tempnameholder = "";
        var scores = [];
        var user = {
          name: "Player",
          time: 0
        }

        //camera
        var cameraOffset = {
          x: 0,
          y: 0,
          scale: 60
        };

        //images
        var mappos = [-17, -70];
        var mapImage = new Image(); // Using optional size for image
        mapImage.src = 'img/map.png';
        var mapImageBackground = new Image(); // Using optional size for image
        mapImageBackground.src = 'img/backGround.png';
        var skyImage = new Image(); // Using optional size for image
        skyImage.src = 'img/sky.png';

***


# Constants

        const WUPKEY = 87;
        const SDOWNKEY = 83;
        const ALEFTKEY = 65;
        const DRIGHTKEY = 68;
        const UPKEY = 38;
        const DOWNKEY = 40;
        const LEFTKEY = 37;
        const RIGHTKEY = 39;



***


# Arrays
        var deathblocks = [];
        var scores = [];
        var replay = [];
        var replays = [];
        var backgroundobjects = [];
        var mappos = [-17, -70];
        var user = {
          name: "Player",
          time: 0
        }
        var cameraOffset = {
          x: 0,
          y: 0,
          scale: 60
        };
        var screenstate = ["Fullscreen ON", "Windowed ON"];
        var maxscreensize;
        var windowsize;

