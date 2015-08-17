## Namespace

WebGLDetector exists into the WebModule namespace.
see: [publish to global](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global)

## API

```js
var wgl = WebGLDetector;

wgl.detect();
wgl.DETECTED          // -> true
wgl.WEBGL_CONTEXT     // -> "wegbl"
wgl.WEBGL_VERSION     // -> "WebGL 1.0 (OpenGL ES 2.0 Chromium)"
wgl.MAX_TEXTURE_SIZE  // -> 16384
```

| properties | value |     |
|------------|-------|-----|
| [WEBGL_CONTEXT](#webgl_context) | "webgl" | enable WebGL or WebGL2 | 
| [WEBGL_VERSION](#webgl_version) | "WebGL 1.0 (...)" | WebGL Version String |
| [MAX_TEXTURE_SIZE](#max_texture_size) | 16384 | Max texture size |

## WebGLDetector.detect

WebGLDetector.detect():void は WebGL 情報の判別を行い、DETECTED, WEBGL_CONTEXT, WEBGL_VERSION, MAX_TEXTURE_SIZE を設定します。  
既に WebGLDetector.DETECTED が true の場合は何もしません。

判別には、iPhone 6 なら 300〜400ms, iPhone 5 なら 500〜600ms ほど時間がかかります。

## DETECTED

判別済みで true になります。

## WEBGL_CONTEXT

document.createElement("canvas").getContext(...) に指定可能な文字列が格納されています。

| values |        |
|---------|--------|	
| "webgl2"	        | enable WebGL2 and WebGL |
| "experimental-webgl2"	| enable WebGL2 and WebGL |
| "webgl"               | enable WebGL  |
| "experimental-webgl"  | enable WebGL  | 
| ""                    | disable WebGL |

```js
if (WebGLDetector.WEBGL_CONTEXT) {
    var canvas = document.createElement("canvas");
    var gl = canvas.getContext(WebGLDetector.WEBGL_CONTEXT);
    ...
}
```

## WEBGL_VERSION

`gl.getParameter(gl.VERSION)` の値です。

```js
WebGLDetector.WEBGL_VERSION // -> "WebGL 1.0 (OpenGL ES 2.0 Chromium)"
```

## MAX_TEXTURE_SIZE

`gl.getParameter(gl.MAX_TEXTURE_SIZE)` の値です。値の範囲は 1024 〜 16384 です。

```js
WebGLDetector.MAX_TEXTURE_SIZE // -> 16384
```