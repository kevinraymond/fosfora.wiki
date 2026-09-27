<img src="https://raw.githubusercontent.com/kevinraymond/fosfora/main/assets/media/hero.webp" alt="Fosfora reacting to music" width="100%">

**Fosfora** is an audio-reactive visual engine: effects that listen, layers that blend, and node chains that bend them. All of it is live, and all of it is driven by the music.

This wiki is the picture-first tour: what it can look like, and how to get there. The full manual lives in the repo's [docs](https://github.com/kevinraymond/fosfora/blob/main/docs/README.md); every page here links into it for the details. Downloads are on the [releases page](https://github.com/kevinraymond/fosfora/releases/latest).

<img src="https://raw.githubusercontent.com/kevinraymond/fosfora/main/assets/media/ui.webp" alt="The Fosfora v2 interface: the layer stack, an effect's controls, the output and the effect catalog" width="100%">

<sub>The v2 interface: Fluvid over a dancer video and Aurora. Footage: Free Stock video by <a href="http://www.videezy.com/">Videezy</a>.</sub>

## Start here

<table>
<tr>
<td width="33%"><a href="trama-node-chains"><img src="https://github.com/kevinraymond/fosfora/releases/download/demo-assets/trama_echo.webp" width="100%" alt="trama: node chains"></a><br><b><a href="trama-node-chains">trama: node chains</a></b><br><sub>Move, spin, echo and recolor one layer, or the whole frame, with a small node graph.</sub></td>
<td width="33%"><a href="Effects-gallery"><img src="https://github.com/kevinraymond/fosfora/releases/download/demo-assets/murmur.webp" width="100%" alt="Effects gallery"></a><br><b><a href="Effects-gallery">Effects gallery</a></b><br><sub>55 built-in effects, every one filmed at default settings on the same piece of music.</sub></td>
<td width="33%"><a href="Layers-and-blending"><img src="https://raw.githubusercontent.com/kevinraymond/fosfora/main/assets/media/tiles/adv_stack.webp" width="100%" alt="Layers & blending"></a><br><b><a href="Layers-and-blending">Layers & blending</a></b><br><sub>Up to eight layers, thirteen blend modes, three of which warp what is beneath them.</sub></td>
</tr>
<tr>
<td width="33%"><a href="Audio-reactivity-and-bindings"><img src="https://raw.githubusercontent.com/kevinraymond/fosfora/main/assets/media/tiles/adv_bindings.webp" width="100%" alt="Audio reactivity & bindings"></a><br><b><a href="Audio-reactivity-and-bindings">Audio reactivity & bindings</a></b><br><sub>83 audio features, plus MIDI, OSC or a phone, and a matrix to route any of them to any parameter.</sub></td>
<td width="33%"><a href="Presets-and-scenes"><img src="https://raw.githubusercontent.com/kevinraymond/fosfora/main/assets/media/tiles/adv_cue.webp" width="100%" alt="Presets & scenes"></a><br><b><a href="Presets-and-scenes">Presets & scenes</a></b><br><sub>Save a look, cue a set, dissolve between them on the beat.</sub></td>
<td width="33%"><a href="Outputs"><img src="https://github.com/kevinraymond/fosfora/releases/download/demo-assets/intarsia.webp" width="100%" alt="Outputs"></a><br><b><a href="Outputs">Outputs</a></b><br><sub>NDI, Spout, Syphon and virtual camera, with real transparency for overlays.</sub></td>
</tr>
</table>

Want to make your own? [Writing your own effects](Writing-your-own-effects).

## Guided tours

Four short tours show you around the interface one part at a time: the part being explained stays lit and the rest of the window dims. **First run** starts by itself the first time you open Fosfora, and all four are under **Tours** at the top right, or in Setup ▸ Tutorials. Esc or *Skip tour* ends one at any point.

<img src="https://github.com/kevinraymond/fosfora/releases/download/demo-assets/tour-first-run.webp" width="100%" alt="First run, step 1 of 5: the audio input is lit and the rest of the window is dimmed, with a note beside it">

<sub>First run, step 1 of 5: choosing what it listens to. Footage in the stack: Free Stock video by <a href="http://www.videezy.com/">Videezy</a>.</sub>

- **First run**: choose what it listens to, find an effect, read the stack, shape it, save it.
- **Bindings**: make a control follow the bass, a MIDI knob or an OSC message.
- **Chains**: build a trama node chain on a layer, and on the master.
- **Layers and blending**: stack layers, blend each onto the ones beneath, and finish the mix on Master.

## Requests and bug reports

Something broken, or something you wish it did? Please [open an issue](https://github.com/kevinraymond/fosfora/issues/new/choose). There is a form for a bug, a feature and a new effect.

<sub>New in v2.0.0: a new interface, with Perform, Build and Setup workspaces. See the [release notes](https://github.com/kevinraymond/fosfora/releases/tag/v2.0.0).</sub>
