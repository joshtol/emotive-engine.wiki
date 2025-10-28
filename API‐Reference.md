# API Reference

Complete reference for all Emotive Engine methods. For detailed examples, see [Examples Gallery](Examples-Gallery).

## Core Methods

### Lifecycle
- `init(canvas)` - Initialize engine (must be called first, returns Promise)
- `start()` - Begin animation loop
- `stop()` - Pause animation
- `destroy()` - Clean up resources

### Emotions
- `setEmotion(name, intensity?)` - Change emotional state (intensity 0-1, default 1.0)
- `getEmotion()` - Get current emotion name

**Available Emotions:** neutral, joy, calm, excited, love, focused, curious, playful, sadness, fear, anger, surprise

### Shapes
- `morphTo(shape, duration?)` - Morph to shape (duration in ms, optional)

**Available Shapes:** circle, heart, star, sun, moon

### Gestures
- `express(gesture, options?)` - Trigger gesture animation
- `stopGesture()` - Stop current gesture
- `performSemanticAction(action, context?)` - Execute pre-choreographed performance

**Available Gestures:** bounce, spin, pulse, glow, breathe, expand, contract, float, sink, shake, tilt, wave

**Semantic Actions:** greet, farewell, celebrate, encourage, comfort, thinking, success, error, warning, listen, respond, question

### Musical Timing
- `setBPM(bpm)` - Set beats per minute (60-180 recommended)
- `getBPM()` - Get current BPM

**Note:** All gesture timings automatically adjust to match BPM.

## Configuration

### Constructor Options

```javascript
new EmotiveMascot({
    canvasId: 'canvas',           // Required: canvas element ID
    targetFPS: 60,                // Target frame rate
    defaultEmotion: 'neutral',    // Starting emotion
    defaultBPM: 120,              // Starting BPM
    particleCount: 300,           // Number of particles
    adaptiveQuality: true,        // Auto-adjust quality for performance
    enableAudio: false            // Enable audio features
})
```

## Events

### Event Listeners
- `on(eventName, callback)` - Register event listener
- `off(eventName, callback)` - Remove event listener

**Available Events:** emotionChange, gestureStart, gestureEnd, shapeComplete, beatDetected, ready

**Example:**
```javascript
mascot.on('emotionChange', (emotion) => {
    console.log('Emotion changed to:', emotion);
});
```

## Audio Integration

- `setAudioReactive(enabled)` - Enable/disable audio reactivity
- `connectAudio(audioSource)` - Connect audio source (MediaStream or HTMLAudioElement)

## State & Info

- `getState()` - Get complete current state object
- `isReady()` - Check if engine is initialized

## Plugin System

- `registerPlugin(plugin)` - Register custom plugin
- `unregisterPlugin(pluginName)` - Unregister plugin

See [Plugin Documentation](https://github.com/joshtol/emotive-engine/tree/main/plugins) for creating custom plugins.

## TypeScript Support

Full TypeScript definitions included. Import types:

```typescript
import EmotiveMascot, { EmotionName, ShapeName } from '@joshtol/emotive-engine';
```

## Quick Example

```javascript
import EmotiveMascot from '@joshtol/emotive-engine';

const canvas = document.getElementById('mascot-canvas');
const mascot = new EmotiveMascot({ canvasId: 'mascot-canvas' });

await mascot.init(canvas);
mascot.start();

mascot.setEmotion('joy');
mascot.morphTo('heart');
mascot.express('bounce');
```

## Need Help?

- [Examples Gallery](Examples-Gallery) - Working code samples
- [Installation & Setup](Installation-and-Setup) - Getting started guide
- [Troubleshooting](Troubleshooting) - Common issues
- [GitHub Discussions](https://github.com/joshtol/emotive-engine/discussions) - Ask questions