Two kinds of effect, both plain text files that **hot-reload while the app runs**:

- **Layer effects** (`.pfx` + WGSL): shaders, multi-pass pipelines, GPU particle systems. Start with [Creating your own effects](https://github.com/kevinraymond/fosfora/blob/main/docs/TUTORIALS.md#creating-your-own-effects) and the [technical guide](https://github.com/kevinraymond/fosfora/blob/main/docs/TECHNICAL.md).
- **trama effects** (`assets/trama/effects/*.wgsl`): one fragment shader with a JSON manifest in its first comment. Save a typo and nothing blanks. The last good version keeps running and the node shows the compiler's message.

One rule worth knowing before you write a `speed` parameter: **never multiply it by `u.time`.** Every change in speed is then multiplied by how long the app has been running, and a modulated speed strobes. List it under `"rates"` in the manifest and use the running total the engine hands you. [`hue_drift.wgsl`](https://github.com/kevinraymond/fosfora/blob/main/assets/trama/effects/hue_drift.wgsl) is the example.

<sub>This page is a starting point, with more to come.</sub>
