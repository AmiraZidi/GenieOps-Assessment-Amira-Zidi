# GenieOps Frontend Assessment

A one-page landing experience built for the GenieOps frontend assessment: a scroll-driven timeline with parallax layers, light beams and a dark mode toggle.

**🌐 Live demo:** [genie-ops-assessment-amira-zidi.vercel.app](https://genie-ops-assessment-amira-zidi.vercel.app/)

![Next.js](https://img.shields.io/badge/Next.js_16-000000?style=flat&logo=next.js&logoColor=fff)
![React](https://img.shields.io/badge/React_19-61DAFB?style=flat&logo=react&logoColor=000)
![Framer Motion](https://img.shields.io/badge/Framer_Motion-0055FF?style=flat&logo=framer&logoColor=fff)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS_4-06B6D4?style=flat&logo=tailwindcss&logoColor=fff)

## Features

- **Scroll-driven timeline:** each step fades and slides in as you scroll, using Framer Motion's `useScroll` and `useTransform`.
- **Parallax section:** background layers move at different speeds to add depth.
- **Dark mode:** a toggle switches the whole page between light and dark themes.
- **Responsive layout** built with Tailwind CSS.

## Components

| Component | Role |
|---|---|
| `Hero.jsx` | Landing section, includes the navbar |
| `Navbar.jsx` | Top navigation with links |
| `ParallaxSection.jsx` | Parallax layers and scroll-based motion |
| `Timeline.jsx` | Tracks scroll progress and drives the steps |
| `Step.jsx` | One timeline step, with glow and visibility tied to scroll |
| `DarkMode.jsx` | Light / dark toggle |

## Run it locally

```bash
git clone https://github.com/AmiraZidi/GenieOps-Assessment-Amira-Zidi.git
cd GenieOps-Assessment-Amira-Zidi
npm install
npm run dev
```

Then open http://localhost:3000.

## Contact

**Amira Zidi**, Full Stack JavaScript / TypeScript Developer
[Portfolio](https://portfolio-amira-zidi.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/amira-zidi/) · [Email](mailto:zidiamira290@gmail.com)
