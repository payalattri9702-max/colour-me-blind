Implementation of Color Oracle (macOS) 👁️🎨

*Real-time Color Blindness Simulator for UI/UX Designers*

I built this native macOS version of Color Oracle to take the guesswork out of accessible design. It is a lightweight, menu-bar utility that shows you in real-time exactly what people with common color vision impairments see when looking at your work.

### 🚀 How It Works

Color Oracle applies a hardware-accelerated, full-screen color filter to your entire display—completely independent of the design software you are using (Figma, Photoshop, browser, etc.). 

Since roughly 8% of all males are affected by some form of color vision impairment, I developed this tool to ensure that modern graphical work, complex data visualizations, and UI/UX dashboards remain highly readable by the widest possible audience.

### 🛠️ Technical Overview

*   **Platform:** Native macOS (Objective-C / Cocoa)
*   **Architecture:** Runs silently in the macOS menu bar with global hotkey support for rapid toggling during design workflows.
*   **Algorithms:** Implements industry-standard mathematical transformations to simulate:
    *   **Deuteranopia** (Common - Green deficiency)
    *   **Protanopia** (Rare - Red deficiency)
    *   **Tritanopia** (Extremely rare - Blue deficiency)
    *   **Grayscale** (Luminance-preserving)

*Note on limitations: Highly saturated colors may experience slight simulation variance due to standard sRGB color space constraints.*

### 📥 Installation & Usage

1. Clone this repository to your local machine.
2. Open and build the project using Xcode.
3. Run the application. It will appear as an icon in your macOS menu bar.
4. Click the menu bar icon (or configure global hotkeys in the preferences) to toggle the different color impairment filters over your active screen.
