# Gif Class

- [**p5Gif Intance**]()
  - [p5Gif.Gif](gif)
  - [p5Gif.loadGif -> new p5Gif.Gif()](gif#constructor)
  - [p5Gif.capture -> new p5Gif.Capture()](capture#constructor)

## Constructor

This allows you to load gif from local file, online source and p5Image Arrray.

###Config

```javascript
gifConfig = {
    width:,
    height:,
    
}
```

### Load gif from local file 
```javascript
var myGif = null;

function setup() {
    // Create canvas
    createCanvas(500, 500);
    //load gif from local file
    myGif = p5Gif.loadGif("test.gif", function(){
        // callback function will run when the gif is loaded 
        this.loop(); //It will loop at the default position (0, 0)
        //this.start();  //It will play only once
        //this.start, this.loop can take a pair of parameters describing the x, y position. 
        //this.loop({x :100, y: 100}) // gif will display at (100, 100)
    });
}

function draw() {
}
```

### Load gif from online source
```javascript
var myGif = null;
var gifLink = "https://media.giphy.com/media/oyx4Eq7XrXhEF9852l/giphy.gif";

function setup() {
    // Create canvas
    createCanvas(500, 500);
    //load gif from link
    myGif = p5Gif.loadGif(gifLink, function(){
        // callback function will run when the gif is loaded 
        this.loop(); //It will loop at the default position (0, 0)
        //this.start();  //It will play only once
        //this.start, this.loop can take a pair of parameters describing the x, y position. 
        //this.loop({x :100, y: 100}) // gif will display at (100, 100)
    });
}

function draw() {
}
```

### Load gif with p5Image
```javascript
var myGif = null;

function setup() {
    // Create canvas
    createCanvas(500, 500);

    // Create a 100*100 blue block 
    var blueImg = createImage(100, 1000);
    blueImg.loadPixels();
    for(var x = 0; x < blueImg.width; x++) {
        for(var y = 0; y < blueImg.height; y++) {
        blueImg.set(x, y, [0, 0, 255]); 
        }
    }
    blueImg.updatePixels();

    // Create a 100*100 red block
    var redImg = createImage(100, 1000);
    redImg.loadPixels();
    for(var x = 0; x < redImg.width; x++) {
        for(var y = 0; y < redImg.height; y++) {
        redImg.set(x, y, [255, 0, 0]); 
        }
    }
    redImg.updatePixels();

    //load gif from p5Image array
    myGif = p5Gif.loadGif([redImg, blueImg], function(){
        // callback function will run when the gif is loaded 
        this.loop(); //It will loop at the default position (0, 0)
        //this.start();  //It will play only once
        //this.start, this.loop can take a pair of parameters describing the x, y position. 
        //this.loop({x :100, y: 100}) // gif will display at (100, 100)
    });
}

function draw() {
}
```