
- Test page: http://uupaa.github.io/WebGLDetector.js/
- WebGL spec: https://www.opengl.org/wiki/Get_Context_Info

## iOS Safari

MAX_TEXTURE_SIZE: 4096

| DEVICE                | OS       | GPU | WEBGL_VERSION | WEBGL_RENDERER |
|-----------------------|----------|-----|---------------|----------------|
| iPad 2                | 8.1.1    | A5  | "WebGL 1.0 (OpenGL ES 2.0 IMGSGX543-113.3)" | |
| iPad 3                | 8.1.3    | A5  | "WebGL 1.0 (OpenGL ES 2.0 IMGSGX543-113.3)" | |
| iPad mini 2           | 8.1.3    | A7  | "WebGL 1.0 (OpenGL ES 2.0 Apple A7 GPU - 50.6.11)" | |
| iPad mini 2           | 11.2.0   | A7  | "WebGL 1.0 (OpenGL ES 2.0 Apple A7 GPU - 111.47)" | Apple A7 GPU |
| iPad Air 2            | 8.1.1    | A8X | "WebGL 1.0 (OpenGL ES 2.0 Apple A8X GPU - 50.6.10)" | |
| iPhone 4s             | 8.1.3    | A5  | "WebGL 1.0 (OpenGL ES 2.0 IMGSGX543-113.3)" | |
| iPhone 5              | 8.1.3    | A6  | "WebGL 1.0 (OpenGL ES 2.0 IMGSGX543-113.3)" | |
| iPhone 5              | 8.2.0 b5 | A6  | "WebGL 1.0 (OpenGL ES 2.0 IMGSGX543-113.3.1)" | |
| iPhone 5              | 8.3.0 b2 | A6  | "WebGL 1.0 (OpenGL ES 2.0 IMGSGX543-115.4)" | |
| iPhone 5              | 10.3.3   | A6  | "WebGL 1.0 (OpenGL ES 2.0 IMGSGX543-129)" | PowerVR SGX 543 |
| iPhone 5s             | 8.1.3    | A7  | "WebGL 1.0 (OpenGL ES 2.0 Apple A7 GPU - 50.6.11)" | |
| iPhone 6              | 8.1.1    | A8  | "WebGL 1.0 (OpenGL ES 2.0 Apple A8 GPU - 50.6.10)" | |
| iPhone 6 Plus         | 8.1.1    | A8  | "WebGL 1.0 (OpenGL ES 2.0 Apple A8 GPU - 50.6.10)" | |
| iPhone 6s             | 9.3.5    | A9  | "WebGL 1.0 (OpenGL ES 2.0 Apple A9 GPU - 77.14)"   | Apple A9 GPU |
| iPhone 6s             | 10.3.3   | A9  | "WebGL 1.0 (OpenGL ES 2.0 Metal - 39.9)"   | Apple A9 GPU |
| iPhone SE             | 9.3.5    | A9  | "WebGL 1.0 (OpenGL ES 2.0 Apple A9 GPU - 77.14)"   | Apple A9 GPU |
| iPhone SE             | 11.1.1   | A9  | "WebGL 1.0 (OpenGL ES 2.0 Metal - 50.8)"   | Apple A9 GPU |
| iPhone 7              | 10.0.1   | A10 | "WebGL 1.0 (OpenGL ES 2.0 Metal - 33)"             | |

iOS 10 以降で、WEBGL_VERSION の仕様が変化し、"Apple A{n} GPU" の文字列の代わりに "Metal" が埋め込まれるようになりました。代わりに WEBGL_RENDERER に "Apple A{n} GPU" が設定されています。

## iOS Simulator

MAX_TEXTURE_SIZE: 4096

| DEVICE                | OS       | GPU | WEBGL_VERSION | WEBGL_RENDERER |
|-----------------------|----------|-----|---------------|----------------|
| iPhone 6s             | 9.3.0    |     | "WebGL 1.0 (OpenGL ES 2.0 APPLE-12.0.41)"  | "Apple Software Renderer" |
| iPhone 6s             | 11.2.0   |     | "WebGL 1.0 (OpenGL ES 2.0 APPLE-16.4.2)"   | "Apple Software Renderer" |
| iPhone SE             | 11.2.0   |     | "WebGL 1.0 (OpenGL ES 2.0 APPLE-16.4.2)"   | "Apple Software Renderer" |

## Android Chrome

| DEVICE                            | OS     | GPU         | WEBGL_VERSION                        | WEBGL_RENDERER |
|-----------------------------------|--------|-------------|--------------------------------------|---|
| Nexus 7 2nd <br>Chrome 40         | 5.0.2  |             | "WebGL 1.0 (OpenGL ES 2.0 Chromium)" |   |
| Nexus 7     <br>Chrome 41         | 5.0.1  |             | "WebGL 1.0 (OpenGL ES 2.0 Chromium)" |   |
| Nexus 5     <br>Chrome 40         | 5.1.0  |             | "WebGL 1.0 (OpenGL ES 2.0 Chromium)" |   |
| HTL23       <br>Chroem wv33       | 4.4.4  |             | "WebGL 1.0 (OpenGL ES 2.0 Chromium)" |   |
| HTL23       <br>Chrome 40         | 4.4.4  |             | "WebGL 1.0 (OpenGL ES 2.0 Chromium)" |   |
| KYV33       <br>Chrome 36         | 4.4.4  | Adreno 330  | "WebGL 1.0 (OpenGL ES 2.0 Chromium)" |   |
| 402SH       <br>Chrome 37         | 4.4.4  | Adreno 330  | "WebGL 1.0 (OpenGL ES 2.0 Chromium)" |   |
| F-02E       <br>Chrome 41         | 4.1.2  | TEGRA AP37  | "WebGL 1.0 (OpenGL ES 2.0 Chromium)" |   |
| Redmi Note 3 Pro <br>Chrome 52    | 5.1.1  | Adreno 510  | "WebGL 1.0 (OpenGL ES 2.0 Chromium)" | "Adreno (TM) 510" |

## Kindle Chromium/Silk

| DEVICE                            | OS     | GPU         | WEBGL_VERSION                        | WEBGL_RENDERER |
|-----------------------------------|--------|-------------|--------------------------------------|---|
| Kindle Fire HDX 7 (3rd) <br>Chrome 37 | 5      |             | "WebGL 1.0 (OpenGL ES 2.0 Amazon)"   |   |
| Kindle Fire 5th <br>Silk              | 5      | Mali-450 MP | "WebGL 1.0 (OpenGL ES 2.0 Chromium)" | "Mali-450 MP" |
| Kindle Fire 5th <br>Chrome 52         | 5      | Mali-450 MP | "WebGL 1.0 (OpenGL ES 2.0 Chromium)" | "Mali-450 MP" |

## Mac Chrome

| DEVICE                           | OS     | GPU             | WEBGL_VERSION                        | WEBGL_RENDERER |
|----------------------------------|--------|-----------------|--------------------------------------|---|
| MBP Retina, Mid 2012 <br>Chrome 40   | 10.9.5 | GeForce GT 650M | "WebGL 1.0 (OpenGL ES 2.0 Chromium)" |   |
| MBP Retina, Mid 2012 <br>Chrome 43   | 10.9.5 | GeForce GT 650M | "WebGL 1.0 (OpenGL ES 2.0 Chromium)" |   |
| MBP Retina, Mid 2014 <br>Chrome 44   | 10.9.5 | Iris Pro        | "WebGL 1.0 (OpenGL ES 2.0 Chromium)" |   |
| MBP Retina, Mid 2014 <br>Chrome 41   | 10.9.5 | Iris Pro        | "WebGL 1.0 (OpenGL ES 2.0 Chromium)" |   |
| MBA 13-inch, Late 2010 <br>Chrome 41 | 10.9.5 | GeForce 320M    | "WebGL 1.0 (OpenGL ES 2.0 Chromium)" |   |

## Mac Safari

| DEVICE                           | OS     | GPU             | WEBGL_VERSION                        | WEBGL_RENDERER |
|----------------------------------|--------|-----------------|--------------------------------------|---|
| MBP Retina, Mid 2014 <br>Safari 9    | 10.9.5 | Iris Pro        | "WebGL 1.0 (2.1 INTEL-10.14.73)" | "Intel Iris Pro OpenGL Engine" |


