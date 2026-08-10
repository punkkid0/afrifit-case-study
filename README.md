# Afrifit — Portfolio Case Study

> **Full source is private.**  
> This repository documents the product, architecture, and engineering work for portfolio review.

**Product name:** Afrifit — Track. Learn. Thrive.  
**Private repo:** `your-food-calculator` (not public)  
**Author:** Oghenovo Kelvin ([@punkkid0](https://github.com/punkkid0))
**Website:** afrifitwellness.com

---

## Problem

Most nutrition apps are built around Western food databases. Users who cook and eat **Nigerian and West African meals** often cannot track real plates (jollof, egusi, suya, waakye, etc.) accurately or get guidance that fits their context.

## Solution

**Afrifit** is a personal nutrition dashboard and recipe analyzer focused on African foods, with:

- Meal analysis (macros, micronutrients, health score)
- Personalized goals (BMR-based)
- Health Hub guidance by life stage, fitness goals, and conditions
- Weekly meal planning + PDF export
- Web app packaged for **Android** via Capacitor
- Optional AI-assisted insights (Grok-backed proxy)

## My role

**Solo full-stack product engineering**

- Product structure and UX flow
- Frontend UI and feature modules
- Firebase Auth + Firestore data model
- Capacitor Android packaging and app config
- Supporting Node proxy for AI features
- Iteration across calculator → dashboard → health → mobile

## Stack

| Layer | Technologies |
|--------|----------------|
| Frontend | HTML/CSS/JavaScript, responsive UI, Chart.js |
| Auth & data | Firebase Auth (email + Google), Cloud Firestore |
| Backend services | Firebase Cloud Functions, Express proxy (AI) |
| Mobile | Capacitor 7, Android |
| APIs / data | USDA FoodData Central, local Nigerian food datasets |
| Hosting | Firebase Hosting (web) |

## Architecture (high level)

```text
[ Web UI / Android WebView ]
           |
           v
   Firebase Auth + Firestore
           |
     +-----+------+
     |            |
     v            v
 Cloud Functions   External APIs
                   (USDA / AI proxy)
```

- Client handles UX, charts, meal builder, planner
- Firestore stores profiles, meals, streaks, hydration
- Functions / Express used for privileged or AI-related calls
- Capacitor wraps the web app for Android distribution

## Features shipped

### Core calculator
- Food search and ingredient builder with portion control
- 160+ Quick Meals (Nigerian, West African, International)
- Full nutrition breakdown (calories, macros, vitamins, minerals)
- Health score (0–100) with pros, cons, and tips
- Animated macro doughnut charts

### Profiles & dashboard
- Email/password + Google sign-in
- Profile setup wizard (age, weight, height, goal, activity)
- Personal dashboard with progress rings and meal history
- Save meals to user history
- Recommendation engine from multi-day patterns

### Health & planning
- Health Hub (life stage, fitness goals, conditions e.g. diabetes/hypertension)
- Weekly meal planner (drag-and-drop)
- PDF export for plans / meal analysis
- Hydration tracker
- Login streak gamification

### Mobile & delivery
- Capacitor Android project and build pipeline
- Firebase Hosting + Functions deploy scripts
- PWA-ready web experience patterns

## Engineering highlights

- Designed for a **real cultural food context**, not generic demo data only
- Split concerns: client UX, auth/data, privileged AI proxy
- Progressive product phases (calculator → accounts → health hub → mobile)
- Android packaging so the same product can ship beyond browser-only

## Screenshots

> Add images under `docs/` after you export them from the app.

```text
docs/
  dashboard.png
  calculator.png
  health-hub.png
  planner.png
  android.png
```

| Area | Caption |
|------|---------|
| Calculator | Meal analysis + health score |
| Dashboard | Goals, history, progress rings |
| Health Hub | Condition-aware guidance |
| Android | Capacitor app shell |

*(Screenshots pending — drop files into `docs/` and they will render here.)*

## Live demo

*(Optional — add when you deploy a safe public demo with sample data only.)*

- Web: `TBD`
- Android APK / Play: `TBD`

## What is intentionally not public

- Full application source
- Production Firebase config / keys
- Private AI API keys
- Internal admin tooling and production data

Source access available **on request** for hiring or serious collaboration.

## Related public work

- Security / tooling under the **ramseverywhere** brand on my GitHub
- [mp4-to-sticker](https://github.com/punkkid0/mp4-to-sticker) — animated sticker WebP tool
- Media pipeline prototypes (ID3 validation; MP3 tag tool may be public after cleanup)

---

### License / usage

© Oghenovo Kelvin. All rights reserved.  
This case study is for **portfolio documentation only**. No license is granted to copy, redistribute, or commercialise the Afrifit product from this material.
