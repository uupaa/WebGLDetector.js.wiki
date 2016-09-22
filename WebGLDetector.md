## Namespace

WebGLDetector exists into the WebModule namespace.
see: [publish to global](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global)

## API

```js
var wgl = WebGLDetector;

wgl.detect();

wgl.DETECTED          // -> true
wgl.WEBGL_CONTEXT     // -> "wegbl"
wgl.WEBGL_VERSION     // -> "WebGL 1.0 (OpenGL ES 2.0 Apple A9 GPU - 77.14)"
wgl.WEBGL_VENDOR      // -> "Apple Inc."
wgl.WEBGL_RENDERER    // -> "Apple A9 GPU"
wgl.WEBGL_SL_VERSION  // -> "WebGL GLSL ES 1.0 (OpenGL ES GLSL ES 1.00)"
wgl.MAX_TEXTURE_SIZE  // -> 4096
```

| properties | value |     |
|------------|-------|-----|
| [DETECTED](#detected)           | true    | Boolean value |
| [WEBGL_CONTEXT](#webgl_context) | "webgl" | Enable WebGL function | 
| [WEBGL_VERSION](#webgl_version) | "WebGL 1.0 (...)" | WebGL Version String |
| [WEBGL_VENDOR](#webgl_vendor)   | "Apple Inc." | Vendor String |
| [WEBGL_RENDERER](#webgl_renderer) | "Apple A9 GPU" | Renderer String |
| [WEBGL_SL_VERSION](#webgl_sl_version) | "WebGL GLSL ES 1.0..." | GL SL Version String |
| [MAX_TEXTURE_SIZE](#max_texture_size) | 4096 | Max texture size |

## WebGLDetector.detect

WebGLDetector.detect():void は WebGL 情報の判別を行い、DETECTED, WEBGL_CONTEXT, WEBGL_VERSION, WEBGL_VENDOR, WEBGL_RENDERER, WEBGL_SL_VERSION, MAX_TEXTURE_SIZE を設定します。  
WebGLDetector.DETECTED が既に true の場合は再取得は行いません。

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

## WEBGL_VENDOR

`gl.getParameter(gl.VENDOR)` または  
`gl.getParameter(gl.getExtension("WEBGL_debug_renderer_info").UNMASKED_VENDOR_WEBGL)` の値です。

```js
WebGLDetector.WEBGL_VENDOR // -> "Apple Inc."
```

## WEBGL_RENDERER

`gl.getParameter(gl.getExtension("WEBGL_debug_renderer_info").UNMASKED_RENDERER_WEBGL)` の値です。

```js
WebGLDetector.WEBGL_RENDERER // -> "Apple A9 GPU"
```

## WEBGL_SL_VERSION

`gl.getParameter(gl.SHADING_LANGUAGE_VERSION)` の値です。

```js
WebGLDetector.WEBGL_SL_VERSION // -> "WebGL GLSL ES 1.0 (OpenGL ES GLSL ES 1.00)"
```

## MAX_TEXTURE_SIZE

`gl.getParameter(gl.MAX_TEXTURE_SIZE)` の値です。値の範囲は 1024 〜 16384 です。

```js
WebGLDetector.MAX_TEXTURE_SIZE // -> 16384
```