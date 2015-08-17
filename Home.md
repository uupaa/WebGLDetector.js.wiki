WebGLDetector.js is WebGL detector.

```js
var wgl = WebGLDetector;

wgl.detect();
wgl.DETECTED          // -> true
wgl.WEBGL_CONTEXT     // -> "wegbl"
wgl.WEBGL_VERSION     // -> "WebGL 1.0 (OpenGL ES 2.0 Chromium)"
wgl.MAX_TEXTURE_SIZE  // -> 16384
```