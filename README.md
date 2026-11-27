# Particle Christmas Tree

Single-file interactive particle Christmas tree with a spiral assembly intro,
responsive WebGL rendering, photo upload, mouse/touch controls, and optional
MediaPipe hand gestures.

## Live site

https://2918223672.github.io/christmas-tree/

For camera gestures, open the live HTTPS site in Chrome, Edge, or Safari and
allow camera access. In-app browsers may block WebGL or camera permissions.

## Controls

- Drag: rotate
- Scroll or pinch: zoom
- `T`: assemble tree
- `S`: scatter particles
- Fist: assemble tree
- Open palm: scatter particles
- Pinch fingers: focus a photo

## Customize

Edit `window.CHRISTMAS_CONFIG` near the end of `index.html`:

```js
window.CHRISTMAS_CONFIG = {
    title: 'Merry Christmas',
    blessing: '圣诞节快乐',
    introDuration: 4.8
};
```

The page is based on MIT-licensed Three.js and the MIT-licensed project
`Timo8848/gesture-Christmas_tree-3d_with_photo`.
