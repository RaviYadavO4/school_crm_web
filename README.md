# 🏫 School CRM — Flutter Web Application

![Flutter Web](https://img.shields.io/badge/Flutter-Web-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?logo=dart&logoColor=white)
![PWA](https://img.shields.io/badge/PWA-Progressive%20Web%20App-5A0FC8?logo=pwa&logoColor=white)

A comprehensive, responsive **School Management & Customer Relationship Management (CRM) Web Application** built with **Flutter Web** and rendered via **CanvasKit**. Designed to simplify administrative workflows, student admissions, staff directories, and academic operations in a modern web interface.

---

## ✨ Key Features

- **🎓 Student & Admission Management:** Track student profiles, inquiries, enrollments, and class assignments efficiently.
- **📊 Administrative Dashboard:** Centralized overview of school operations, records, and daily workflows.
- **⚡ CanvasKit High-FPS Rendering:** Smooth data tables, crisp typography, and consistent UI rendering across desktop and tablet screens.
- **📲 Progressive Web App (PWA):** Includes `manifest.json` and `flutter_service_worker.js` for fast asset caching and installable web access.
- **📱 Responsive Web Design:** Optimized for widescreen office monitors as well as mobile browsers.

---

## 🛠 Tech Stack

- **Framework:** Flutter Web (CanvasKit Renderer)
- **Language:** Dart (Compiled to `main.dart.js`)
- **Web Standards:** HTML5, Service Worker (`flutter_service_worker.js`), Web App Manifest (`manifest.json`)

---

## 📂 Build & Deployment Structure

```text
school_crm_web/
├── assets/                     # Compiled fonts, images, and AssetManifest files
├── canvaskit/                  # WebAssembly (Wasm) & JS CanvasKit rendering engine
├── icons/                      # PWA & app launcher icons
├── favicon.png                 # Browser tab icon
├── flutter.js                  # Flutter web engine loader
├── flutter_bootstrap.js        # Web initialization & configuration script
├── flutter_service_worker.js   # Offline caching & PWA service worker
├── index.html                  # Web application entry point
├── main.dart.js                # Compiled Dart application bundle
├── manifest.json               # PWA metadata & display configuration
├── version.json                # Build version & package metadata
└── README.md                   # Project documentation
```

---

## 🚀 Live Hosting & Local Preview

Since this repository contains the production-ready Flutter Web build, you can host it directly or preview it locally:

1. **GitHub Pages (One-Click Hosting):**
   - Go to **Repository Settings → Pages**.
   - Select the `master` branch and `/ (root)` folder, then click **Save** to deploy live!

2. **Run Locally:**
   ```bash
   git clone https://github.com/RaviYadavO4/school_crm_web.git
   cd school_crm_web
   npx serve .
   ```

---

## 👨‍💻 Author

**Ravi Yadav**
- GitHub: [@RaviYadavO4](https://github.com/RaviYadavO4)

---

<p align="center">
  Built with ❤️ using <b>Flutter Web</b>
</p>
