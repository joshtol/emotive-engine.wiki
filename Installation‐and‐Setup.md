## Installation

### Via npm
\`\`\`bash
npm install @joshtol/emotive-engine
\`\`\`

### Via CDN
\`\`\`html
<script src="https://unpkg.com/@joshtol/emotive-engine@2.5.1/dist/emotive-engine.min.js"></script>
\`\`\`

## Quick Start

[Pull code from README lines 30-51]

## Common Setup Issues

### Canvas Not Found
**Problem:** `Cannot read property 'getContext' of null`
**Solution:** Ensure canvas element exists before calling init()
\`\`\`javascript
// ❌ Wrong
const mascot = new EmotiveMascot({canvasId: 'canvas'});
await mascot.init(canvas); // canvas might not exist yet

// ✅ Correct
document.addEventListener('DOMContentLoaded', async () => {
    const canvas = document.getElementById('canvas');
    const mascot = new EmotiveMascot({canvasId: 'canvas'});
    await mascot.init(canvas);
});
\`\`\`

### Initialization Order
**Critical:** Always call `init(canvas)` before `start()`
\`\`\`javascript
await mascot.init(canvas); // Must await
mascot.start();            // Then start
\`\`\`

## Next Steps
- [API Reference](API-Reference) - Learn all methods
- [Examples](Examples-Gallery) - See working code