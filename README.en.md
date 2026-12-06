[![Version](https://img.shields.io/badge/version-3.4.1-blue.svg)](https://github.com/qah-er/sahel-mono-digits/releases/tag/3.4.1) [![License: OFL-1.1](https://img.shields.io/badge/license-OFL--1.1-green.svg)](LICENSE.txt) [![Live Demo](https://img.shields.io/badge/Sahel_Mono_Digits-Live_Demo-blue)](https://qah-er.github.io/sahel-mono-digits/)

## Preview
![preview](preview.gif)

## Languages/زبان‌ها

[English](README.en.md) | [فارسی](README.md)

# Sahel Mono Digits
A modified version of the [Sahel font](https://github.com/rastikerdar/sahel-font), modified by **Qaher Marufiazar**. The original font was created by [Saber Rastikerdar](https://github.com/rastikerdar) (in his memory).  

This version modifies **only the Persian (۰۱۲۳۴۵۶۷۸۹)** and **Kurdish/Arabic (٠١٢٣٤٥٦٧٨٩)** digits to make them **monospaced (tabular)**, which is especially useful for clocks, timers, counters, and tabular data.

---

## 🛠️ Modifications in This Version
- Persian digits (`۰۱۲۳۴۵۶۷۸۹`) are now **monospaced**.
- Kurdish/Arabic digits (`٠١٢٣٤٥٦٧٨٩`) are now **monospaced**.
- Useful for **timers**, **counters**, **tables**, and **financial data**.

---

## 📦 Installation & Usage

### 1️⃣ Using CDN (Recommended)
The easiest way to include **Sahel Mono Digits** is via jsDelivr.

**Load all weights:**

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/qah-er/sahel-mono-digits@3.4.1/dist/font-face.css">
```

**Load a single weight (Regular example):**

```css
@font-face {
    font-family: 'Sahel Mono Digits';
    src: url('https://cdn.jsdelivr.net/gh/qah-er/sahel-mono-digits@3.4.1/dist/webfonts/Sahel-Mono-Digits.woff2') format('woff2');
    font-weight: 400;
    font-style: normal;
    font-display: swap;
}
```

For other weights, change both the filename and `font-weight` as shown below.

| Weight | `font-weight` | WOFF2 filename |
| --- | ---: | --- |
| Light | 300 | `Sahel-Mono-Digits-Light.woff2` |
| Regular | 400 | `Sahel-Mono-Digits.woff2` |
| SemiBold | 600 | `Sahel-Mono-Digits-SemiBold.woff2` |
| Bold | 700 | `Sahel-Mono-Digits-Bold.woff2` |
| Black | 900 | `Sahel-Mono-Digits-Black.woff2` |

These CDN URLs require a public repository and the published `3.4.1` tag.

---

### 2️⃣ Local Installation
Download the font files and include them with `@font-face`:

```css
@font-face {
    font-family: 'Sahel Mono Digits';
    src: url('dist/webfonts/Sahel-Mono-Digits.woff2') format('woff2'),
         url('dist/webfonts/Sahel-Mono-Digits.woff') format('woff'),
         url('dist/ttf/Sahel-Mono-Digits.ttf') format('truetype');
    font-weight: 400;
    font-style: normal;
    font-display: swap;
}
```

##### Note:
- Web fonts are in `dist/webfonts/` folder  (`.woff`, `.woff2`)
- Desktop fonts are in `dist/ttf/` folder  (`.ttf`)

---

## 💻 Usage Examples
Apply the font in your CSS:

```css
body {
    font-family: 'Sahel Mono Digits', sans-serif;
}
```

Example in HTML:
```html
<p style="font-family: 'Sahel Mono Digits', sans-serif; font-size: 1.5rem; line-height: 1.6;">
    <strong>Persian (فارسی):</strong> ۱۲۳۴۵۶۷۸۹۰ <br>
    <strong>Kurdish/Arabic (کوردی/عربی):</strong> ٠١٢٣٤٥٦٧٨٩
</p>
```

## 📄 License
Modifications: © 2025 Qaher Marufiazar (Qaf).  
Original typeface: © 2016 Saber Rastikerdar.  

Licensed under the **SIL Open Font License 1.1**; see [`LICENSE.txt`](LICENSE.txt). As noted by the upstream project, non-Arabic glyphs and data borrowed from Open Sans are under the Apache License 2.0; see [`LICENSE-APACHE-2.0.txt`](LICENSE-APACHE-2.0.txt).
