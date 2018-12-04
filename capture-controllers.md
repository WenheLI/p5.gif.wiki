# Capture Class

## Manual

- [p5Gif.Capture](capture)
  - [capture.controllers](capture-controllers)
  - [capture.startUntil()](capture-startuntil)
  - [capture.finish()](capture-finish)

## Controllers

Controllers to control on the record state of capture.

#### capture.start()

To start record the frames in the background.

```js
var recorder = p5Gif.capture();
    recorder.start();
```

#### capture.stop()

To stop the capturing immediately **(the record cannot be started again)**

```js
var recorder = p5Gif.capture();
    recorder.start();
    
    ... // some code here
    
    recorder.stop();
```

#### capture.pause() / capture.resume()

To pause recording the frames immediately, **(in this case, you can start again (with resume) to continue recording later)**

```js
var recorder = p5Gif.capture();
    recorder.start();

    ... // some code here

    recorder.pause();

    ... // some code here

    recorder.resume();
```