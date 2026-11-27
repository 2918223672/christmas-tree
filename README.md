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
- Pinch fingers: focus a photo after uploading
- Victory sign: next photo
- Pointing index finger: previous photo
- Thumb up/down: zoom in/out
- I-Love-You sign: reset the scene
- Camera button: switch between front and rear cameras

## Customize

Edit `window.CHRISTMAS_CONFIG` near the end of `index.html`:

```js
window.CHRISTMAS_CONFIG = {
    title: 'Merry Christmas',
    blessing: '圣诞节快乐',
    introDuration: 4.8
};
```

## References

The page uses MIT-licensed Three.js and is based on the MIT-licensed project
`Timo8848/gesture-Christmas_tree-3d_with_photo`. Gesture stabilization and
classification were informed by `sanderdesnaijer/map-gesture-controls`, while
the layered snow motion was informed by `SahilK-027/Elemental-Serenity`.
