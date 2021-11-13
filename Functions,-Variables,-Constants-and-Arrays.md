# Functions

## Game file

**window.onload:** <br>
> Defines canvas and important variables for game setup. 

**checkSize:** <br>
> Checks the current size of the user's browser.

**changeWindowSize:** <br>
> Button to open up the changeScreen function.

**changeScreen:** <br>
> Changes the users screen width and height to any of the set resolutions they picked (768x600 etc)

**startGame:** <br>
> Runs when the page loads, creating the Menu screen and the key codes to select options.

**resizeCanvas:** <br>
> Changes the canvas width and height to the resolution the user set in changeScreen function.

**goFullScreen:** <br>
> If the full screen option is selected it will request the browser to go full screen.

**mainloop:** <br>
> 

**drawImg:** <br>
> Set up function to draw images onto canvas

**gradientSmooth:** <br>
>

**trigH:** <br>
> 

**returnAngleFromGrad:** <br>
> 

**collisionsBetweenLine:** <br>
> 

**similtaniouseY:** <br>
> 

**biggest:** <br>
> 

**smallest:** <br>
> 

**returnYIntercept:** <br>
> 

**drawLine:** <br>
> 

**grid:** <br>
> 

**X:** <br>
> 

**Y:** <br>
> 

**colourRect:** <br>
> 

**camera:** <br>
> 

**rotate:** <br>
> 

**drawSquare:** <br>
> 

## RigidBody Js file

**constructor(worldx, worldy,width, heigh, xSpeed, ySpeed, rotSpeed, friction, colour, mass, angle, bounciness, maxspeed, areachecksize , gravity)** <br>
> Stores the variables for defining the player's character.

**physics:** <br>
> All the physics related functions and if statements for the player's square including rotation, friction, angle, bounce and collisions.

**speedLimit:** <br>
> Sets the max speed limit for the player in order to not break the game.

**draw:** <br>
> Setup function for drawing the player onto canvas.

**lineBounceInteraction:** <br>
> Calculates the reaction (collisions) between the lines (floor, walls) and player and runs it.

**collision:** <br>
> 







***


# Variables

      var canvas, ctx;

      var screenstate = ["Fullscreen ON","Windowed ON"];
      var fullScreen = true;
      var maxscreensize;
      var windowsize;

      var player = new rigidBody(0.5,0,1,1,0,-5,0.1);
      var maxrotspeed;;
      var maxverticalspeed;
      var playermovespeed;
      var playerJumpSpeed;

      let velocityPerpendicular;
      let horisontaltoboxvelocity;
      let _pDown;

      let linearEnergyTransferRatio;
      let rotationMomentumTransfered;
      let c_p =;
      
      let anglelline;
      let pointNow;
      let anglecheck;

      let maxloops;
      let testThis = JSON.parse(JSON.stringify(this));



      let _w;
      let rot_v;
      let _L;
      let _I;

      var newtotalV;
      var newvelocityangle;

      var mapImage = new Image(); // Using optional size for image
      mapImage.src = 'img/map.png';
      var mapImageBackground = new Image(); // Using optional size for image
      mapImageBackground.src = 'img/backGround.png';
      var skyImage = new Image(); // Using optional size for image
      skyImage.src = 'img/sky.png';


      var framesPerSecond;


***


# Constants

     const UPKEY; <br>
     const DOWNKEY; <br>
     const LEFTKEY; <br>
     const RIGHTKEY; <br>



***


# Arrays

    var blocks = [];
    var boxColliders = [];
    var mappos = [];


    var cameraOffset = {};
    var line = {};
    var line2 = {}
    let check = [];

