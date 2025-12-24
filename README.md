# RETROGRAIN

A beautifully designed web app for applying authentic film stock emulations to your digital images. Inspired by 1950s-70s midcentury modern design (think IBM, GE, and NASA control rooms), Retrograin brings the warmth and character of analog film to your photos—right in your browser.

## What It Does

Upload an image, pick a film stock preset, tweak the settings, and watch the magic happen in real-time. Want to create custom presets? Save them locally and they'll be there whenever you come back.

## Film Stocks

- **IMAX 70mm** – Barely any grain, butter-yellow highlights, cyan shadows
- **Kodak Gold 200** – Warm, visible grain, soft and glowing aesthetic
- **CineStill 800T** – Tungsten-balanced with that signature red halation glow
- **Portra 400** – World's finest grain at 400 speed, perfect skin tones
- **Tri-X 400** – Classic B&W with fine grain and beautiful contrast
- **Ektar 100** – Ultra-vivid, punchy saturation, virtually grainless

## How to Use

1. Open `index.html` in your browser
2. Click the upload area or drag an image in
3. Select a film preset from the sidebar
4. Fine-tune with sliders: grain, color grading, exposure, vignette, effects
5. Export as JPG, PNG, or WEBP

## Features

- **Real-time preview** – See changes instantly as you adjust
- **Custom presets** – Save your own film stock profiles (stored locally)
- **Advanced controls** – Grain (intensity, size, type), color grading, exposure, shadows, highlights, vignette, halation, dust & scratches
- **Pure client-side** – No server needed, no uploads, your images stay private
- **Beautiful UI** – Midcentury modern aesthetic with analog button feels

## Technical

Built as a single HTML file with:
- Canvas API for real-time image processing
- Perlin noise for organic grain
- LUT-style color grading
- localStorage for persistent custom profiles

## The Presets Are Legit

Each film stock preset is calibrated to match real-world characteristics based on research into how photographers actually use these films. We're not faking it—IMAX 70mm really does have barely any grain, Ektar really is punchy and vivid, and CineStill really does glow when overexposed.

---

Just open it up and start creating. No dependencies, no installation, no fuss.
