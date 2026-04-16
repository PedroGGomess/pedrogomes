# Case Study: Herdade em Grândola — A Luxury Real Estate Landing Page with 3D Experience

**Pedro Gomes · Developer · 2025–2026**

---

## TL;DR

Designed and developed a luxury real estate landing page for a 12-hectare rural property in Grândola, Alentejo. The platform features a 3D hero scene built with Three.js, bilingual navigation (PT/EN), an image gallery, interactive location mapping, and visit scheduling — all designed to attract high-value buyers for a property 20 minutes from Comporta and 1h15 from Lisbon.

---

## The Property

Herdade em Grândola is a 12-hectare rural estate for sale in Grândola, Alentejo, Portugal. Key features:

- **12 hectares** of land with building rights up to 500m²
- **3 natural water sources** (self-sufficient water supply)
- **Dual access** to the property
- **20 minutes** from Comporta, **1h15** from Lisbon
- Premium location in one of Portugal's most sought-after rural areas

## The Challenge

Selling a high-value rural property requires more than a listing on an aggregator. The target buyer is someone looking for a lifestyle investment — they need to feel the property before visiting it. The platform had to communicate luxury, exclusivity, and the emotional pull of the Alentejo landscape, while providing practical information and a clear path to scheduling a visit.

## What I Built

### Immersive Landing Page

A single-page application with multiple dedicated sections, designed with a "warm cream" luxury aesthetic:

- **3D Hero Scene** — Built with Three.js, creating an immersive entry point that sets the tone before any text is read
- **Property Details** — Key facts about the land, building capacity, water sources, and access
- **Gallery** — High-quality image carousel using Embla Carousel with smooth transitions
- **Location** — Interactive map showing proximity to Comporta, Lisbon, and key landmarks
- **Visit Scheduling** — Integrated booking section for property viewings

### Bilingual Experience

Full PT/EN navigation — essential for a property that appeals to both Portuguese buyers and international investors (British, Dutch, German, and Scandinavian buyers are active in the Alentejo/Comporta corridor).

### Design Language

The visual design follows a "quiet luxury" approach: warm cream palette, serif typography for headings, generous whitespace, and subtle Framer Motion animations. The design intentionally avoids aggressive real estate aesthetics — it feels more like a boutique hotel website than a property listing.

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | Vite 5 + React 18 + TypeScript |
| Styling | Tailwind CSS |
| Components | shadcn/ui |
| Animations | Framer Motion |
| 3D Scene | Three.js |
| Routing | React Router v6 |
| Carousel | Embla Carousel |
| Deploy | Lovable (auto-deploy from GitHub `main` branch) |

## Architecture Notes

- **Vite 5** for fast dev builds and optimized production bundles
- **React 18** with TypeScript for type-safe component architecture
- **Three.js** hero scene loads asynchronously to avoid blocking the initial page render
- **Framer Motion** handles scroll-triggered animations and page transitions
- **Lovable** syncs with the GitHub repo for continuous deployment — every push to `main` updates the live preview

## Current Status

Live at preview stage: `preview--herdade-em-grandola.lovable.app`, synced with the `main` branch on GitHub via Lovable auto-deploy.

## What This Project Demonstrates

This project shows the ability to translate a physical product (land) into a digital experience that communicates value, emotion, and exclusivity. It combines frontend engineering depth (Three.js 3D scenes, Framer Motion animations, responsive design) with product thinking (what does a high-value buyer need to see and feel before they schedule a visit?). The bilingual approach and luxury design language reflect an understanding of the target market and buyer psychology.

---

*Pedro Gomes · pgomes1706@gmail.com · github.com/PedroGGomess*
