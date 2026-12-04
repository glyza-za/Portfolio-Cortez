# Glyza Cortez · Portfolio

Personal portfolio of **Glyza Sophia D. Cortez**, a 4th-year Computer Engineering student at National University – Laguna, working across full-stack development, AI and computer vision, and hardware–software integration.

🔗 **Live site:** https://glyzacortez.netlify.app

![Preview of the portfolio](og.png)

## Features

- **3D keypad navigation.** An interactive G·L·Y·Z·A keypad built with three.js. Hover a key to preview a section, click to jump to it, or press the letters on your keyboard.
- **Satyr, the assistant.** An animated pixel-art helper in the top bar who blinks, greets visitors and answers common questions about me from answers I wrote.
- **Organized with tabs.** Skills and certificates are sorted into tabs by area, and a "What I bring" section links each strength to its proof.
- **EVHUB system diagram** showing how the phone, web app, MySQL database, Raspberry Pi 5, ESP32, relay board and charging module connect.
- **Resume section** with a preview, download and full-view buttons.
- **Phone menu** with every section, numbered.
- **Journey timeline.** A scroll-animated timeline from my first year to my capstone.
- **Light and dark mode.** Dark by default; each visitor's choice is remembered.
- **Boot screen, signal-trace cursor and starfield background** with circuit traces.
- **Certificates.** The certifications on my resume first, with more behind a "Show more" button; each can be viewed full size.
- **Contact form** powered by Netlify Forms.
- **Phone-first layout.** Designed to read comfortably on phones, from 320 px up to large monitors. Supports keyboard navigation, and respects reduced-motion settings.
- **Fast.** Images load only when needed, and the 3D library loads after the page appears.

## Project featured

**EVHUB: Solar-Powered Charging Station for E-Trike and E-Quad** (capstone project)

A solar-powered charging station for electric vehicles in Barangay Milagrosa, Calamba, Laguna, with three voltage-specific ports (48 V, 51.2 V and 60 V) that support KUDA and NWOW e-trike and e-quad models. Users register, reserve a port by scanning a QR code and monitor their charging from their phone; administrators manage the station through a dashboard.

My contribution:
- Integrated the ESP32, Raspberry Pi 5, relay board and charging module into one system
- Built the web app where users register, reserve a port by QR code and monitor charging
- Built the admin dashboard and the MySQL database behind it
- Wrote the ESP32 firmware in C++ that switches the relay for each port
- Connected the Raspberry Pi 5 and ESP32 over USB serial using JSON messages
- Deployed the web app on Vercel

Tech stack: Python, JavaScript, HTML/CSS, C++ (ESP32 firmware), Raspberry Pi 5, USB Serial (JSON), MySQL, Vercel, Git/GitHub

## Built with

HTML, CSS and vanilla JavaScript · [three.js](https://threejs.org/) (3D keypad) · Canvas API (background and cursor effects) · Netlify (hosting and forms)

No framework or build step: the whole site is one `index.html` plus an `assets` folder.

## Project structure

```
index.html      the whole site (markup, styles and scripts)
assets/         photo, certificate images, Satyr sprites
resume.pdf      downloadable resume
og.png          link-preview image for social media
_headers        Netlify caching rules
```

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
npx serve .
```

The contact form only sends messages once the site is deployed on Netlify.

## Deploy

Drag the folder (or a zip of it) onto [Netlify Drop](https://app.netlify.com/drop), or connect this repository in Netlify. Then turn on **Forms → Form detection** so contact messages arrive.

## Contact

- Email: glyzacortez27@gmail.com
- LinkedIn: [linkedin.com/in/glyzascortez](https://www.linkedin.com/in/glyzascortez)
- GitHub: [github.com/glyza-za](https://github.com/glyza-za)

---

© 2026 Glyza Sophia D. Cortez
