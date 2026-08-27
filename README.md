# Progressive Image Encoding

Interactive pages that show how an image can be sent as a quadtree: cut the picture into four quadrants, cut each quadrant again, and send one number per node. The decoder paints a rough version after a handful of bytes and keeps sharpening as more arrive.

![Encoder, transport pipe and decoder side by side](screenshot.png)

**[See it live](https://photo-enhancer.app/learn/progressive-image-encoding/scene1.html)** on photo-enhancer.app.

Watch the explainer:

- [Instagram](https://www.instagram.com/coding.with.indy?igsi=MXZjNzRxYzUyNnN4cg%3D%3D&utm_source=qr)
- [YouTube](https://youtube.com/shorts/KBU0uamjE6s?feature=share)
- [TikTok](https://vm.tiktok.com/ZN8Nv9nqm/)

## The pages

Each file is self contained. Open it in a browser, no build step.

| File | What it shows |
|---|---|
| `scene1.html` | Structure. Click the image to split it into four. Every square becomes a node in a tree, each row one level deeper. Hover a tile to see where it lives in the source. |
| `scene2.html` | Averaging. Run a level and watch every node merge its pixels into one average, then label itself with the difference from its parent. A strip lists the values sent, and a side panel shows what the decoder holds so far. |
| `scene3.html` | The full encoder and decoder. Breadth first walk, adaptive splitting on a threshold, a byte pipe in the middle, and a decoder that rebuilds the frame from nothing but the stream. |

## How it works

1. Start with a square greyscale image (128 × 128 here).
2. The root node is the whole image. Its average brightness is the first value sent.
3. Split into four quadrants. Each child averages its pixels and sends the difference between its average and its parent's.
4. Repeat, level by level. The decoder walks the same order, so it already knows which rectangle each incoming value belongs to. No coordinates travel on the wire.
5. Because the coarse levels arrive first, the picture is recognisable long before it is finished. A viewer can scroll past and the server stops sending.

`scene3.html` adds the adaptive part: a node only splits when its pixels stray further than a threshold from the node's mean, so flat regions cost one byte and busy regions get detail.

## Controls

- Click the image or press `→` to split a level, `←` to merge one back.
- In `scene2.html`, click a row or press `Enter` to encode that level.
- In `scene3.html`, drag the step slider or press space to play the stream. Arrow keys single step.
- Load your own image with the Load image button; it gets resized and converted to greyscale.

## Licence

MIT
