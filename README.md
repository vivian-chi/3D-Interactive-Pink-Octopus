# 🐙 Interactive Pink Octopus

A stunning, lightweight 3D interactive vignette featuring a stylized pink octopus. Built with Three.js and modern vanilla JavaScript.

[**🔗 View Live Demo!**](https://vivian-chi.github.io/3D-Interactive-Pink-Octopus/)

![Project Preview](preview.png)

## ✨ Features

-   **3D Interactive Model**: A soft, matte-finished octopus that reacts to your presence.
-   **Intelligent Tracking**: The octopus tilts and rotates to follow your mouse or touch input.
-   **Organic Motion**: Realistic floating drift using Lissajous-style 3D paths for an unpredictable, watery feel.
-   **Dynamic Shaders**: Custom `MeshPhysicalMaterial` setup providing a soft "vinyl" aesthetic with subtle sheen and clearcoat.
-   **Responsiveness**: Fully responsive design that scales perfectly across devices.
-   **Single-File Architecture**: Optimized for zero-build deployment using Import Maps and CDN-based dependencies.

## 🚀 Quick Start

Since this project uses modern browser features like **Import Maps**, you don't need `npm` or any build tools.

1.  Clone the repository:
    ```bash
    git clone https://github.com/your-username/interactive-octopus.git
    ```
2.  Serve the folder using a local HTTP server:
    ```bash
    # If you have Python
    python3 -m http.server 8000
    
    # Or if you have Node.js
    npx serve .
    ```
3.  Open `http://localhost:8000` in your browser.

## 🛠️ Technical Details

-   **Engine**: [Three.js](https://threejs.org/) (R165)
-   **Model Format**: GLB (Binary glTF)
-   **Architecture**: Vanilla HTML/CSS/JS (No bundler required)
-   **Material**: `MeshPhysicalMaterial` with custom orbital drift logic.

## 🎨 Aesthetics

The project focuses on a "Pastel Premium" aesthetic:
-   **Background**: `#F2D0D5` (Soft Pink)
-   **Lights**: Multi-directional pink-tinted lighting for soft shadows.
-   **Interactions**: Smooth lerp transitions for acceleration and deceleration.

## 📄 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.
