# MediaPipe non-SIMD fallback

RichChecker US already loads MediaPipe Vision from its own `js/vendor/mediapipe` directory. When the browser’s WebAssembly SIMD feature test fails, `FilesetResolver.forVisionTasks()` selects `vision_wasm_nosimd_internal.js` and `vision_wasm_nosimd_internal.wasm`. The deployed directory previously lacked both files.

The added pair comes from the Apache-2.0-licensed [`@mediapipe/tasks-vision@1.0.0`](https://www.npmjs.com/package/@mediapipe/tasks-vision/v/1.0.0) package. Both files retain their published npm integrity SHA-256 bytes. The existing SIMD bundle, WASM and face model remain unchanged. The shipped SIMD WASM differs from that package’s SIMD build, so runtime pairing is established by the regression test, not assumed from version numbers.

Run `node tools/nosimd_fallback_qa.mjs` to test model initialization and face detection in Chromium with and without WebAssembly SIMD. This is not a physical-device reproduction of previous Android or iOS errors.

See `LICENSE-APACHE-2.0.txt` for the license text.
