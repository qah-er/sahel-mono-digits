[![Version](https://img.shields.io/badge/version-3.4.1-blue.svg)](https://github.com/qah-er/sahel-mono-digits/releases/tag/3.4.1) [![License: OFL-1.1](https://img.shields.io/badge/license-OFL--1.1-green.svg)](LICENSE.txt) [![Live Demo](https://img.shields.io/badge/Sahel_Mono_Digits-Live_Demo-blue)](https://qah-er.github.io/sahel-mono-digits/)

## پیش‌نمایش
![preview](preview.gif)

## Languages/زبان‌ها

[English](README.en.md) | [فارسی](README.md)

# فونت ساحل مونو ارقام 

**ساحل مونو ارقام** نسخهٔ ویرایش‌شده‌ای از [فونت ساحل](https://github.com/rastikerdar/sahel-font) است که توسط **قاهر معروفی آذر** ویرایش شده و طراحی اولیهٔ آن توسط [صابر راستی‌کردار](https://github.com/rastikerdar) انجام شده است (روحش شاد).

در این نسخه، تنها **اعداد فارسی (۰۱۲۳۴۵۶۷۸۹)** و **اعداد کوردی/عربی (٠١٢٣٤٥٦٧٨٩)** به‌صورت **ثابت‌عرض (Monospaced / Tabular)** طراحی شده‌اند. این تغییر باعث می‌شود که این فونت برای **نمایش زمان، شمارنده‌ها، جداول و داده‌های مالی** بسیار مناسب‌تر باشد.

---

## 🛠️ تغییرات اعمال‌شده در این نسخه
- اعداد فارسی (`۰۱۲۳۴۵۶۷۸۹`) به حالت **ثابت‌عرض** تغییر یافتند.
- اعداد عربی/کردی (`٠١٢٣٤٥٦٧٨٩`) به حالت **ثابت‌عرض** تغییر یافتند.
- بدون هیچ تغییری در حروف و سایر گلیف‌ها.
- بهینه‌سازی برای **ساعت‌ها، تایمرها، شمارنده‌ها و داده‌های عددی**.

---

## 📦  راهنمای نصب برای وب

### 1️⃣ استفاده از CDN (روش پیشنهادی)
ساده‌ترین راه به‌کارگیری این فونت‌ها، استفاده از CDN است.

**بارگذاری همهٔ وزن‌ها:**

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/qah-er/sahel-mono-digits@3.4.1/dist/font-face.css">
```

**بارگذاری فقط یک وزن (نمونه: Regular):**

```css
@font-face {
    font-family: 'Sahel Mono Digits';
    src: url('https://cdn.jsdelivr.net/gh/qah-er/sahel-mono-digits@3.4.1/dist/webfonts/Sahel-Mono-Digits.woff2') format('woff2');
    font-weight: 400;
    font-style: normal;
    font-display: swap;
}
```

برای وزن‌های دیگر، نام فایل و مقدار `font-weight` را مطابق جدول تغییر دهید.

| وزن | `font-weight` | نام فایل WOFF2 |
| --- | ---: | --- |
| Light | 300 | `Sahel-Mono-Digits-Light.woff2` |
| Regular | 400 | `Sahel-Mono-Digits.woff2` |
| SemiBold | 600 | `Sahel-Mono-Digits-SemiBold.woff2` |
| Bold | 700 | `Sahel-Mono-Digits-Bold.woff2` |
| Black | 900 | `Sahel-Mono-Digits-Black.woff2` |

لینک‌های CDN پس از انتشار مخزن عمومی و تگ `3.4.1` قابل استفاده خواهند بود.

---

### 2️⃣ نصب به صورت محلی
فایل فونت‌ها را دانلود کرده و هر کدام از وزن‌های مدنظر خود را با استفاده از
<span dir="ltr"><code>@font-face</code></span> به CSS پروژهٔ خود اضافه کنید. برای مثال وزن معمولی فونت به این شکل اضافه می‌شود:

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

##### توجه:
- فونت‌های وب در پوشهٔ `dist/webfonts/` قرار دارند  (فرمت‌های `woff`و `woff2`)
- فونت‌های دسکتاپی در پوشهٔ `dist/ttf/` قرار دارند  (فرمت `ttf`)

---

## 💻 مثال‌های استفاده
معرفی فونت به عنوان یک استایل CSS:

```css
body {
    font-family: 'Sahel Mono Digits', sans-serif;
}
```

یک مثال در HTML:
```html
<p style="font-family: 'Sahel Mono Digits', sans-serif; font-size: 1.5rem; line-height: 1.6;">
    <strong>Persian (فارسی):</strong> ۱۲۳۴۵۶۷۸۹۰ <br>
    <strong>Kurdish/Arabic (کوردی/عربی):</strong> ٠١٢٣٤٥٦٧٨٩
</p>
```

## 📄 مجوز
تغییرات: © ۲۰۲۵ قاهر معروفی آذر (قاف).  
فونت اصلی: © ۲۰۱۶ صابر راستی‌کردار.  


این پروژه تحت مجوز **SIL Open Font License 1.1** منتشر می‌شود. متن کامل در [`LICENSE.txt`](LICENSE.txt) قرار دارد. گلیف‌ها و داده‌های غیرعربیِ برگرفته از Open Sans طبق اعلام پروژهٔ اصلی تحت Apache License 2.0 هستند؛ متن آن در [`LICENSE-APACHE-2.0.txt`](LICENSE-APACHE-2.0.txt) آمده است.
