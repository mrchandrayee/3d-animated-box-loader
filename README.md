# 3D Animated Box Loader

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-blue?style=for-the-badge&logo=github)](https://mrchandrayee.github.io/3d-animated-box-loader/)
[![HTML](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org) [![CSS](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org) [![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](./LICENSE)

A runnable recreation of the uploaded 16.63-second screen recording.

## What the recording shows

- Black background with a lime-green heading: **3D Animated Box Loader**
- A small, glowing 3D cube rotates continuously in the center of the screen.
- The cube visibly changes orientation and face colors as it rotates.
- Small colored geometric streaks/particles appear around the cube during the rotation.
- A dark code-editor panel below the animation shows CSS for a 3D loader.

## CSS visible in the recording

The editor clearly shows these core properties and values:

```css
.loader {
  position: relative;
  width: 100px;
  height: 100px;
  transform-style: preserve-3d;
  animation: rotate 4s infinite linear;
}

.loader span {
  position: absolute;
  width: 100%;
  height: 100%;
  border: 2px solid #fff;
  background: rgba(0, 150, 255, .5);
}

@keyframes rotate {
  0% {
    transform: rotateX(0) rotateY(0) rotateZ(0);
  }
  100% {
    transform: rotateX(360deg) rotateY(360deg) rotateZ(360deg);
  }
}
```

The screen recording shows the CSS editor at a small scale, so some lines are not fully legible. The declarations above capture the visible core pattern and the project recreates the six-sided cube with layered faces. The colored floating particles are added to match the visual behavior seen in the video; their exact original source is not fully readable.

## Run locally

1. Extract the ZIP.
2. Open `index.html` in Chrome, Firefox, Safari, or Edge.
3. The cube starts rotating automatically.
4. Scroll the code panel to inspect the CSS.

No npm install, server, framework, or external assets are needed.

## Files

- `index.html` — page structure and CSS source preview
- `style.css` — 3D cube faces, rotation, glow, and particle motion
- `script.js` — tiny initialization hook
- `README.md` — this guide

## 👨‍💻 Author

**mrchandrayee** · [GitHub](https://github.com/mrchandrayee)

## 📄 License

[MIT License](./LICENSE)
