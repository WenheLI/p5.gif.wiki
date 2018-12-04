# Capture Class

## Manual

- [p5Gif.Capture](capture)
  - [capture.controllers](capture-controllers)
  - [capture.startUntil()](capture-startuntil)
  - [capture.finish()](capture-finish)

## capture.finish(callback)

Finish recording and return [p5Gif](gif.md) instance.

```js
var recorder = p5Gif.capture();
    recorder.start();
        
    ... // some code here

    recorder.stop();
    recorder.finish(function (myGif) {
        gif = myGif; // save the instance
    });
```
