# Troubleshooting

Common issues and solutions for Emotive Engine.

## Installation Issues

### Package Not Found

**Symptom:** `npm install @joshtol/emotive-engine` fails

**Solution:** Check npm registry and version

```bash
npm view @joshtol/emotive-engine
npm install @joshtol/emotive-engine@latest
```

### Import Errors

**Symptom:** `Cannot find module '@joshtol/emotive-engine'`

**Solution:** Check import syntax

```javascript
// ✅ Correct - default import
import EmotiveMascot from '@joshtol/emotive-engine';

// ❌ Wrong - named import
import { EmotiveMascot } from '@joshtol/emotive-engine';
```

---

## Initialization Issues

### Canvas Not Found Error

**Symptom:** `Cannot read property 'getContext' of null`

**Solution:** Ensure canvas exists before initialization

```javascript
// ✅ Correct
document.addEventListener('DOMContentLoaded', async () => {
    const canvas = document.getElementById('mascot-canvas');
    if (!canvas) {
        console.error('Canvas not found!');
        return;
    }
    const mascot = new EmotiveMascot({ canvasId: 'mascot-canvas' });
    await mascot.init(canvas);
    mascot.start();
});
```

### Init Not Awaited

**Symptom:** Methods fail or mascot doesn't render

**Solution:** Always await `init()` before calling other methods

```javascript
// ❌ Wrong
mascot.init(canvas);
mascot.start();  // Fails - init not complete

// ✅ Correct
await mascot.init(canvas);
mascot.start();
```

### Wrong Initialization Order

**Symptom:** Nothing renders or errors occur

**Solution:** Follow correct initialization order

```javascript
// ✅ Correct order
const mascot = new EmotiveMascot({ canvasId: 'canvas' });  // 1. Create
await mascot.init(canvas);                                  // 2. Init
mascot.start();                                             // 3. Start
```

---

## Performance Issues

### Low FPS on Mobile

**Symptom:** Animations are choppy or slow on mobile devices

**Solution:** Reduce particle count and enable adaptive quality

```javascript
const isMobile = /iPhone|iPad|iPod|Android/i.test(navigator.userAgent);

const mascot = new EmotiveMascot({
    canvasId: 'canvas',
    particleCount: isMobile ? 100 : 300,
    adaptiveQuality: true,
    targetFPS: isMobile ? 30 : 60
});
```

### High CPU Usage

**Symptom:** Fan runs hot, high CPU usage

**Solution:** Lower particle count and target FPS

```javascript
const mascot = new EmotiveMascot({
    canvasId: 'canvas',
    particleCount: 150,      // Lower particle count
    targetFPS: 30,           // Lower FPS target
    adaptiveQuality: true    // Enable auto-adjustment
});
```

### Blurry or Pixelated Canvas

**Symptom:** Canvas appears blurry or low resolution

**Solution:** Let the engine handle canvas sizing, only set CSS dimensions

```html
<!-- ❌ Wrong - sets internal resolution -->
<canvas id="canvas" width="400" height="400"></canvas>

<!-- ✅ Correct - CSS only -->
<canvas id="canvas"></canvas>
<style>
    #canvas {
        width: 400px;
        height: 400px;
    }
</style>
```

---

## Animation Issues

### BPM Not Syncing

**Symptom:** Animations don't match music tempo

**Solution:** Set BPM before triggering gestures

```javascript
mascot.setBPM(120);           // Set BPM first
mascot.express('pulse');      // Then trigger gesture
```

### Gestures Don't Play

**Symptom:** `express()` doesn't trigger animations

**Solution:** Ensure mascot is initialized and started

```javascript
await mascot.init(canvas);
mascot.start();               // Must call start()
mascot.express('bounce');     // Now works
```

### Emotions Don't Change

**Symptom:** `setEmotion()` has no visible effect

**Solution:** Wait for previous transitions to complete, or check emotion name

```javascript
// Check if emotion name is valid
const validEmotions = ['neutral', 'joy', 'calm', 'excited', 'love', 
                       'focused', 'curious', 'playful', 'sadness', 
                       'fear', 'anger', 'surprise'];

mascot.setEmotion('joy');  // ✅ Valid
mascot.setEmotion('happy'); // ❌ Invalid - use 'joy' instead
```

---

## TypeScript Issues

### Type Definitions Not Found

**Symptom:** TypeScript can't find type definitions

**Solution:** Types are included, check your import

```typescript
// ✅ Correct
import EmotiveMascot from '@joshtol/emotive-engine';

// Types are automatically included
const mascot: EmotiveMascot = new EmotiveMascot({
    canvasId: 'canvas'
});
```

### Type Errors on Emotion/Shape Names

**Symptom:** TypeScript complains about emotion or shape names

**Solution:** Import and use type definitions

```typescript
import EmotiveMascot, { EmotionName, ShapeName } from '@joshtol/emotive-engine';

const emotion: EmotionName = 'joy';      // Type-safe
const shape: ShapeName = 'heart';        // Type-safe

mascot.setEmotion(emotion);
mascot.morphTo(shape);
```

---

## Framework-Specific Issues

### React: Mascot Initializes Multiple Times

**Symptom:** Multiple mascot instances created, memory leak

**Solution:** Use `useRef` and cleanup in `useEffect`

```javascript
const mascotRef = useRef(null);

useEffect(() => {
    const initMascot = async () => {
        mascotRef.current = new EmotiveMascot({ canvasId: 'canvas' });
        await mascotRef.current.init(canvasRef.current);
        mascotRef.current.start();
    };

    initMascot();

    // Cleanup on unmount
    return () => {
        mascotRef.current?.destroy();
    };
}, []); // Empty deps - run once only
```

### Next.js: Window/Document Not Defined

**Symptom:** `ReferenceError: document is not defined`

**Solution:** Use 'use client' directive and dynamic import

```javascript
'use client';

import { useEffect } from 'react';
import EmotiveMascot from '@joshtol/emotive-engine';

// Or use dynamic import
import dynamic from 'next/dynamic';

const MascotComponent = dynamic(() => import('./MascotComponent'), {
    ssr: false
});
```

### Vue: Canvas Not Ready in `mounted()`

**Symptom:** Canvas ref is null in mounted hook

**Solution:** Use `nextTick` to ensure DOM is ready

```javascript
async mounted() {
    await this.$nextTick();
    this.mascot = new EmotiveMascot({ canvasId: 'canvas' });
    await this.mascot.init(this.$refs.canvas);
    this.mascot.start();
}
```

---

## Audio Integration Issues

### Audio Not Reactive

**Symptom:** Mascot doesn't react to audio

**Solution:** Enable audio and connect audio source

```javascript
const mascot = new EmotiveMascot({
    canvasId: 'canvas',
    enableAudio: true  // Must enable
});

await mascot.init(canvas);
mascot.start();

const audio = document.getElementById('audio-element');
await mascot.connectAudio(audio);
mascot.setAudioReactive(true);
```

### Beat Detection Not Working

**Symptom:** `beatDetected` events don't fire

**Solution:** Ensure audio is playing and volume is sufficient

```javascript
const audio = document.getElementById('audio-element');
audio.volume = 0.5;  // Ensure volume > 0
audio.play();

await mascot.connectAudio(audio);
mascot.on('beatDetected', (beat) => {
    console.log('Beat detected:', beat);
});
```

---

## Still Having Issues?

If you're still experiencing problems:

1. **Check the [Examples](Examples-Gallery)** - See working code
2. **Search [Discussions](https://github.com/joshtol/emotive-engine/discussions)** - Someone may have had the same issue
3. **Ask in [Q&A](https://github.com/joshtol/emotive-engine/discussions/categories/q-a)** - Community can help
4. **Open an [Issue](https://github.com/joshtol/emotive-engine/issues)** - Report bugs

When asking for help, include:
- Emotive Engine version (`npm list @joshtol/emotive-engine`)
- Browser and version
- Framework (React, Vue, etc.) and version
- Minimal code example that reproduces the issue
- Console errors (if any)