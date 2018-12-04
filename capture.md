# Capture Class

## Manual

- [p5Gif.Capture](capture)
  - [capture.controllers](capture-controllers)
  - [capture.startUntil()](capture-startuntil)
  - [capture.finish()](capture-finish)

## Constructor

This is a quick simple to manually record p5 canvas to a gif.

## Constructor Config

```js
var config = {
    canvas: "defaultCanvas0",
    top: 0,
    left: 0,
    width: -1, 
    height: -1,
    framerate: 10
};
recorder = p5Gif.capture(config);
```

#### config.canvas

The Dom Id of the canvas to capture the gif from. `default: "defaultCanvas0"`

#### config.top / config.left

The top, left boundry of the capture range. (Unit: canvas pixel) `default: {top: 0, left: 0}`

#### config.width / config.height

The width, height of the capture range. (Unit: canvas pixel, -1 meaning the size of canvas) `default: {width: -1, height: -1}`

#### config.framerate

The framerate of gif to record. (Unit: fps) `default: 10`

## Getters

```js
console.log(recorder.delay);
```

## Example

```js
var gif = null;
var recorder = null;
var recordStarted = false;

function setup() {
    createCanvas(400, 400);
    recorder = p5Gif.capture(); // initialize capture instance
}

function draw() {
    background(220);

    // an example in p5js official website to draw rotating shapes
    push();
    translate(width * 0.5, height * 0.5);
    rotate(frameCount / 200.0);
    polygon(0, 0, 100, 3);
    pop();

    if (recordStarted == false && frameCount < 300) {

        recordStarted = true; // mark record as started
        recorder.start(); // start recording

    } else if (recordStarted == true && frameCount > 300) {

        recordStarted = false; // mark record as stopped
        recorder.stop(); // stop recording
        recorder.finish(function (myGif) { // finish recording, a p5gif instance will be returned in the callback
            gif = myGif; // save the instance
            gif.download(); // download the gif
        });

    }
}

// an example in p5js official website to draw rotating shapes
function polygon(x, y, radius, npoints) {
    var angle = TWO_PI / npoints;
    beginShape();
    for (var a = 0; a < TWO_PI; a += angle) {
        var sx = x + cos(a) * radius;
        var sy = y + sin(a) * radius;
        vertex(sx, sy);
    }
    endShape(CLOSE);
}
```