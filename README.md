<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d0d0d,40:0a1a0a,80:0d3b0d,100:00ff88&height=220&section=header&text=✦%20AR%20Gallery&fontSize=60&fontColor=00ff88&animation=fadeIn&fontAlignY=38&desc=📱%20Marker-Based%20Augmented%20Reality%20Gallery%20%7C%20No%20App%20Required&descAlignY=60&descColor=aaaaaa&descSize=15" width="100%"/>

</div>

<div align="center">

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=18&pause=1000&color=00FF88&center=true&vCenter=true&width=750&lines=✦+Augmented+Reality+Photo+Gallery;📱+Works+in+ANY+Smartphone+Browser;🎯+Point+Camera+at+Marker+→+Gallery+Appears;🖼️+Single+Mode+%2B+Fan+Gallery+Mode;🔮+A-Frame+%2B+AR.js+—+Zero+Install;🌍+Android+%26+iOS+Universal+Support;⚡+30-Frame+Smoothing+—+Ultra+Stable)](https://git.io/typing-svg)

</div>

<div align="center">

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![A-Frame](https://img.shields.io/badge/A--Frame_1.3-EF2D5E?style=for-the-badge)
![AR.js](https://img.shields.io/badge/AR.js-Marker_AR-00ff88?style=for-the-badge)
![WebXR](https://img.shields.io/badge/WebXR-3D_Web-0078d4?style=for-the-badge)
![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-Live-181717?style=for-the-badge&logo=github)
![License](https://img.shields.io/badge/License-MIT-orange?style=for-the-badge)

</div>

<div align="center">

[![Live Demo](https://img.shields.io/badge/🔗_LIVE_DEMO-tcode--motion.github.io%2Far--photo-00ff88?style=for-the-badge)](https://tcode-motion.github.io/ar-photo/)
[![Star](https://img.shields.io/github/stars/Tcode-Motion/ar-photo?style=for-the-badge&color=yellow)](https://github.com/Tcode-Motion/ar-photo/stargazers)
[![Forks](https://img.shields.io/github/forks/Tcode-Motion/ar-photo?style=for-the-badge&color=blue)](https://github.com/Tcode-Motion/ar-photo/forks)

</div>

---

<div align="center">

```
╔══════════════════════════════════════════════════════════════════════╗
║                                                                      ║
║   Point your phone at a marker.                                      ║
║   Watch a photo gallery appear floating in mid-air.                  ║
║   No app. No install. Just a browser.  — Tcode-Motion ⚡              ║
╚══════════════════════════════════════════════════════════════════════╝
```

</div>

---

## ✦ About

A **universal marker-based AR photo gallery** built with A-Frame and AR.js — works in any modern smartphone browser, no app install required. Point your phone camera at the Hiro marker on any screen and watch a full photo gallery materialize floating in 3D space.

> 🎯 *Single file. Zero build tools. Pure web AR magic.*

---

## 🚀 Live Demo

<div align="center">

| 🔗 Link | 📖 Description |
|:---:|:---|
| **[tcode-motion.github.io/ar-photo](https://tcode-motion.github.io/ar-photo/)** | Live AR Gallery — open on your phone |
| **[Hiro Marker](https://ar-js-org.github.io/AR.js/data/images/HIRO.jpg)** | Open this on your PC/monitor as the AR target |

</div>

---

## 📱 How to Use

```
Step 1 → Open the Live Demo on your PHONE
         👉 https://tcode-motion.github.io/ar-photo/

Step 2 → Open the Hiro Marker on your PC / monitor
         👉 https://ar-js-org.github.io/AR.js/data/images/HIRO.jpg

Step 3 → Tap "Launch Camera" on your phone
         → Allow camera access when prompted

Step 4 → Point your phone camera at the Hiro Marker on your screen

Step 5 → ✨ AR Gallery appears floating on the marker!
         → Use Prev / Next to browse, or switch to Gallery Mode
```

> Camera access needs a secure context. Use the HTTPS GitHub Pages
> link on your phone, or localhost on a computer. Opening
> index.html as a local file, or over plain HTTP, will block the
> camera. To test a fork locally on a computer, run
> `python3 -m http.server 8000` in the repo folder and open
> http://localhost:8000/ . For phone testing, deploy to GitHub
> Pages so the page loads over HTTPS.

---

## 🖼️ Features

| ✨ Feature | 📖 Description |
|:---|:---|
| 🖼️ **Single Mode** | Browse photos one at a time with Prev / Next navigation |
| 🌀 **Gallery Mode** | All 5 photos in a beautiful fan/ring arrangement |
| ⚡ **Ultra Stable** | 30-frame smoothing algorithm — zero hand-shake jitter |
| 🌍 **Universal** | Works on Android & iOS — any phone, any modern browser |
| 📦 **No App Needed** | 100% web-based, zero install, zero friction |
| 🎯 **Marker-Based AR** | Standard Hiro marker for rock-solid tracking |
| 💡 **Single File App** | Entire gallery in one `index.html` — no build process |

---

## 🛠️ Tech Stack

<div align="center">

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![A-Frame](https://img.shields.io/badge/A--Frame_1.3-EF2D5E?style=for-the-badge)
![AR.js](https://img.shields.io/badge/AR.js-00ff88?style=for-the-badge)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

</div>

| Library | Version | Purpose |
|:---|:---:|:---|
| **[A-Frame](https://aframe.io/)** | 1.3 | WebXR / 3D scene framework — renders the AR world |
| **[AR.js](https://ar-js-org.github.io/AR.js-Docs/)** | Latest | Marker-based AR tracking in the browser |
| **aframe-look-at-component** | 0.8.0 | Keeps every photo facing the camera |
| **HTML5 / JavaScript** | — | App logic, gallery navigation, image management |
| **GitHub Pages** | — | Zero-cost live hosting |

> 🔥 No build tools. No backend. No npm. No app store. Open a browser — it works.

---

## 📂 Project Structure

```
ar-photo/
├── index.html              ← 🚀 Entire app — single file, no build
├── images/
│   ├── photo1.jpg          ← Personal photo
│   ├── gallery1.png        ← Mountain Lake
│   ├── gallery2.png        ← Abstract Art
│   ├── gallery3.png        ← Cyberpunk City
│   └── gallery4.png        ← Architecture
├── .nojekyll               ← GitHub Pages config
├── .gitignore
└── README.md
```

---

## ➕ Add Your Own Photos

Customizing the gallery takes **5 simple steps:**

**Step 1** — Drop your image into `images/`:
```
images/your-photo.jpg
```

**Step 2** — Register it in `<a-assets>` inside `index.html`:
```html
<a-assets>
  <!-- existing images... -->
  <img id="img5" src="images/your-photo.jpg" crossorigin="anonymous">
</a-assets>
```

**Step 3** - Add it to the gallery ring. Keep look-at so the photo
always faces the camera, and spread the X positions out again so
the fan stays even:

```html
<a-entity id="galleryRing">
  <!-- existing images... -->
  <a-image src="#img5" position="3.7 0 0.7" scale="1.6 1.6 1.6" look-at="[camera]"></a-image>
</a-entity>
```

**Step 4** - Update the JavaScript arrays. IDs need the leading
hash, exactly as in the current code:

```javascript
const IMAGE_IDS   = ['#img0', '#img1', '#img2', '#img3', '#img4', '#img5'];
const IMAGE_NAMES = ['Your Photo', 'Mountain Lake', 'Abstract Art', 'Cyberpunk City', 'Architecture', 'Your New Photo'];
```

**Step 5** - Search index.html for "all 5 photos" and update the
count in that toast text to match your new total.

Done! ✅ Refresh — your photo is now in the AR gallery.

---

## 🎯 How AR.js Marker Tracking Works

```
📱 Phone Camera
      ↓
  Captures live video frame
      ↓
  AR.js scans for HIRO marker pattern
      ↓
  Calculates marker position & orientation in 3D space
      ↓
  A-Frame renders 3D scene anchored to marker coordinates
      ↓
  ✨ Photos appear floating in augmented reality
```

The **Hiro marker** is a high-contrast black-and-white pattern AR.js reliably detects even in varying lighting.

---

## 🌐 Deploy Your Own Fork

```bash
# 1. Fork this repo on GitHub

# 2. Clone your fork
git clone https://github.com/YOUR-USERNAME/ar-photo.git
cd ar-photo

# 3. Add your photos to images/
# 4. Edit index.html with your IMAGE_IDS and IMAGE_NAMES

# 5. Push to GitHub
git add .
git commit -m "Add my photos to AR gallery"
git push

# 6. Enable GitHub Pages:
#    Settings → Pages → Source: master branch → / (root)
#    Live URL: https://YOUR-USERNAME.github.io/ar-photo/
```

---

## 📜 Requirements

| Requirement | Details |
|:---|:---|
| **Device** | Any smartphone (Android or iOS) |
| **Browser** | Any modern mobile browser (Chrome, Safari, Firefox) |
| **Camera** | Rear camera with camera permission granted |
| **AR Target** | Hiro Marker on any screen or printed |
| **Internet** | Required to load A-Frame + AR.js from CDN |

---

## 🤝 Contributing

Contributions welcome! Ideas:
- 🎵 Audio / video AR support
- 🎨 Custom marker support (beyond Hiro)
- 📐 More gallery layout modes (grid, stack, spiral)
- 🌙 Dark UI overlay theme

⭐ **Star the repo** if you find it useful!

---

## 👨‍💻 Author

<div align="center">

**Tanmoy — Tcode-Motion**

[![GitHub](https://img.shields.io/badge/GitHub-Tcode--Motion-181717?style=for-the-badge&logo=github)](https://github.com/Tcode-Motion)
[![YouTube](https://img.shields.io/badge/YouTube-Sach%20Ka%20Switch-FF0000?style=for-the-badge&logo=youtube)](https://youtube.com/@sachkaswitch)
[![Live Demo](https://img.shields.io/badge/Live_Demo-ar--photo-00ff88?style=for-the-badge)](https://tcode-motion.github.io/ar-photo/)

*"Predict the future by coding it." ⚡*

</div>

---

## 📄 License

MIT — free to use, fork, and modify.

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:00ff88,50:0d3b0d,100:0d0d0d&height=120&section=footer&text=✦%20Point.%20Tap.%20Reality%20Augmented.&fontSize=20&fontColor=00ff88&animation=fadeIn&fontAlignY=65" width="100%"/>

</div>
