# chromium-tflite-native

A Chromium patch that exposes on-device TFLite inference to web pages via `window.tfliteNative`.

## What it does

Adds a new Web API — `window.tfliteNative` — that lets JavaScript running in a secure context run TensorFlow Lite models bundled with the browser. Inference executes in the browser process on a background thread, keeping the renderer and UI threads unblocked.

## Architecture

```
Renderer (JS/Blink)           Browser process
─────────────────             ───────────────────────────────
window.tfliteNative           TFLiteNativeServiceImpl
  └─ TFLiteNative                (DocumentService, per-frame)
       └─ TFLiteNativeSession ←→ TFLiteNativeSessionImpl
                                    └─ tflite::Interpreter
                                         (background SequencedTaskRunner)
```

Communication between renderer and browser uses Mojo IPC (`blink.mojom.TFLiteNativeProvider` / `TFLiteNativeSession`).

## JavaScript API

```js
// Create a session (secure context required)
const session = await window.tfliteNative.createSession({ delegate: 'cpu' }); // or 'gpu'

// Load a bundled model by name (no extension)
await session.loadModel('mobilenet_v2-1-0-224');

// Run inference with float32 input
const output = await session.run(new Float32Array([/* 224×224×3 pixels */]));

// Run inference with int32 input (for NLP models — token IDs)
await session.loadModel('distilbert-base-uncased-finetuned-sst-2-english');
const logits = await session.runInt32(new Int32Array([tokenIds]));
// attention_mask is auto-generated from non-zero token IDs

await session.dispose();
```

`createSession`, `loadModel`, `run`, and `runInt32` all return Promises and throw `DOMException` on failure.

## Bundled models

| Model | Input | Use case |
|---|---|---|
| `mobilenet_v2-1-0-224` | `Float32Array` (224×224×3) | Image classification |
| `distilbert-base-uncased-finetuned-sst-2-english` | `Int32Array` (token IDs) | Sentiment analysis |

Models are copied next to the Chrome executable under `models/` at build time.

## Hardware acceleration

- **`cpu`** (default) — XNNPACK-accelerated CPU inference, 4 threads
- **`gpu`** — OpenCL delegate; falls back to an error if OpenCL is unavailable

## Files changed

| Path | Role |
|---|---|
| `third_party/blink/public/mojom/tflite_native/tflite_native.mojom` | Mojo IPC interface definition |
| `third_party/blink/renderer/modules/tflite_native/` | Blink renderer bindings and IDL |
| `chrome/browser/tflite_native/` | Browser-process service and session implementations |
| `chrome/browser/chrome_browser_interface_binders.cc` | Registers the Mojo interface with the frame |
| `chrome/browser/tflite_native/models/` | Bundled `.tflite` model files |
