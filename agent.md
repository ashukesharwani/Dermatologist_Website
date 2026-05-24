# AGENT CONTEXT DOCUMENT
# Aura Dermatology & Aesthetics — Premium Single-Page Website
> Feed this file to any future AI agent working on this project to instantly get up to speed on what has been built, how it is configured, and what remains to be done.

---

## 🏥 Project Overview

| Field | Details |
|---|---|
| **Project Name** | Aura Dermatology & Aesthetics Website |
| **Project Type** | Premium Single-Page Application (SPA) |
| **Location** | `c:\Users\Ashutosh\OneDrive\Desktop\Dermatologist_Website\` |
| **Technology** | Pure HTML, inline CSS, vanilla JavaScript |
| **Styling** | Tailwind CSS via Play CDN (no build step needed) |
| **Fonts** | Google Fonts — `Playfair Display` (headings) + `Inter` (body) |
| **Deployment** | GitHub Pages with GitHub Actions CI/CD |

---

## 🎨 Branding & Design System

| Token | Value |
|---|---|
| Background White | `#FFFFFF` |
| Sand Section BG | `#FBF9F6` (Tailwind class: `bg-sand`) |
| Sage Green Accent | `#7A9A82` (Tailwind class: `text-sage`, `bg-sage`) |
| Obsidian Text | `#1F2937` (Tailwind class: `text-obsidian`) |
| Dark Footer BG | `#151D28` |
| WhatsApp Green | `#25D366` / Hover: `#128C7E` |

All custom tokens are extended inside a `tailwind.config` script block at the top of `index.html` — no external config file required.

---

## 📁 Project File Structure

```
Dermatologist_Website/
│
├── index.html                        ← Core single-page app (HTML + CSS + JS)
├── .env                              ← LOCAL ONLY — private secrets, never committed to Git
├── .gitignore                        ← Blocks .env and OS junk from going to GitHub
├── README.md                         ← Setup guide and pipeline documentation
│
├── .github/
│   └── workflows/
│       └── deploy.yml                ← GitHub Actions CI/CD auto-deploy pipeline
│
└── assets/
    └── images/                       ← Drop local images here (optional)
        ├── doctor.jpg                ← Dr. Prachi Gaikwad profile photo
        ├── service1.jpg              ← Clinical Acne & Scar Therapy card
        ├── service2.jpg              ← Anti-Aging & Laser Resurfacing card
        ├── service3.jpg              ← Advanced Skin Cancer Screenings card
        ├── social1.jpg               ← Social media grid image 1
        ├── social2.jpg               ← Social media grid image 2
        ├── social3.jpg               ← Social media grid image 3
        └── social4.jpg               ← Social media grid image 4
```

> ⚠️ **Image Fallback System**: If any local image (e.g. `doctor.jpg`) is missing, the website uses an `onerror` attribute to automatically load a matching high-resolution Unsplash fallback. The site looks great even without local images.

---

## 🗂️ index.html — Section Layout Map

The entire website lives in a single file. Here is the section order:

| Section | HTML ID/Element | Line Range (approx.) |
|---|---|---|
| Tailwind CDN + Config | `<script>` | 18–51 |
| Custom CSS (micro-animations, scrollbars, glassmorphic nav) | `<style>` | 53–103 |
| Fixed Glassmorphic Navbar | `<nav id="navbar">` | 107–162 |
| Mobile Slide-In Drawer | `<div id="mobile-menu">` | 164–217 |
| Luxury Hero Section | `<header id="home">` | 220–293 |
| Clinic Philosophy / About | `<section id="about">` | 296–330 |
| Services Grid (3 cards) | `<section id="services">` | 333–459 |
| Social Media Feed (4-col grid) | `<section id="socials">` | 462–546 |
| Floating WhatsApp Badge | `<a>` (fixed position) | 549–570 |
| Detailed Footer | `<footer>` | 573–711 |
| JavaScript (navbar scroll, mobile menu) | `<script>` | 713–716 |

---

## 👩‍⚕️ Clinic & Doctor Details

| Field | Value |
|---|---|
| **Clinic Name** | Aura Dermatology & Aesthetics |
| **Lead Dermatologist** | Dr. Prachi Gaikwad |
| **Credentials** | MD Dermatology \| Board-Certified Skin Specialist |
| **Phone (display)** | +1 (555) 754-6687 *(placeholder in footer — update as needed)* |
| **Email** | concierge@auraderma.com *(placeholder — update as needed)* |
| **Address** | 104 Sterling Plaza, 5th Avenue, Luxury District, NY 10019 *(placeholder)* |

---

## 💬 WhatsApp Integration

All WhatsApp links use the following pre-filled booking template format:

```
https://wa.me/PHONENUMBER?text=Hello%20Aura%20Dermatology,%20I%20would%20like%20to%20book%20a%20skin%20consultation.%20My%20name%20is%20____%20and%20my%20preferred%20date%20is%20____.
```

### WhatsApp Links placed at:
1. Desktop navbar "Book via WhatsApp" button
2. Mobile drawer "Book via WhatsApp" button
3. Hero section "Schedule Appointment" CTA button
4. Service card 1: "Book Now" (Clinical Acne & Scar Therapy) — custom service text
5. Service card 2: "Book Now" (Anti-Aging & Laser Resurfacing) — custom service text
6. Service card 3: "Book Now" (Advanced Skin Cancer Screenings) — custom service text
7. Persistent floating bottom-right WhatsApp badge (fixed position, bounces)

---

## 🔐 Environment Variables & Secrets

### Local `.env` file (never committed to GitHub):
```env
WHATSAPP_NUMBER=919172486695
INSTAGRAM_HANDLE=auraderma
FACEBOOK_HANDLE=auraderma
```

### GitHub Repository Secrets (for CI/CD injection):
| Secret Name | Purpose | Current Fallback in Code |
|---|---|---|
| `WHATSAPP_NUMBER` | WhatsApp international number | `919172486695` |
| `INSTAGRAM_HANDLE` | Instagram handle (without @) | `auraderma` |
| `FACEBOOK_HANDLE` | Facebook page slug | `auraderma` |

> The CI/CD pipeline uses a Python script inside `deploy.yml` to read these GitHub secrets and **replace the hardcoded values in `index.html`** during the build step, before uploading to GitHub Pages. If a secret is not set, the hardcoded default value in the file is used.

---

## 🚀 CI/CD Pipeline — GitHub Actions

**File**: `.github/workflows/deploy.yml`
**Trigger**: Every `git push` to the `main` branch (or manual trigger from GitHub Actions tab)

### Pipeline Steps:
1. `actions/checkout@v4` — Checks out the repository codebase.
2. **Inject Secrets** — Python script replaces hardcoded values with GitHub Secrets (if set).
3. `actions/configure-pages@v4` — Sets up the GitHub Pages environment.
4. `actions/upload-pages-artifact@v3` — Packages the root directory as the deployment artifact.
5. `actions/deploy-pages@v4` — Deploys the artifact to the live GitHub Pages URL.

### To activate GitHub Pages:
> In the GitHub repository → **Settings** → **Pages** → **Source** → Change from *Deploy from a branch* to **GitHub Actions**.

---

## 🌐 Social Media Handles

| Platform | Handle / URL |
|---|---|
| Instagram | `instagram.com/auraderma` |
| Facebook | `facebook.com/auraderma` |

Social links appear in: Desktop Navbar, Mobile Drawer, Social Section footer text, Page Footer.

---

## 🖼️ Services (3 Cards)

| Card | Type Tag | Price |
|---|---|---|
| Clinical Acne & Scar Therapy | Therapeutic | FROM $150 |
| Anti-Aging & Laser Resurfacing | Aesthetics | FROM $290 |
| Advanced Skin Cancer Screenings | Prevention | FROM $180 |

Each card includes:
- Image (local path with Unsplash fallback)
- Service type badge
- Title, description
- Price & individual WhatsApp "Book Now" link

---

## ⚙️ Git Setup Instructions (for future agent)

> Git is NOT installed on this machine yet. The user needs to install Git first.

```powershell
# 1. Install Git from https://git-scm.com/download/win

# 2. Inside project folder, initialize Git
git init

# 3. Stage all files (.env is excluded by .gitignore)
git add .

# 4. First commit
git commit -m "Initial release: Aura Dermatology premium website"

# 5. Rename to main
git branch -M main

# 6. Connect to GitHub repository
git remote add origin https://github.com/YOUR_USERNAME/Dermatologist_Website.git

# 7. Push code
git push -u origin main
```

---

## ✅ What Has Been Completed

- [x] Premium single-page `index.html` built (all HTML, CSS, JS in one file)
- [x] Tailwind CDN configured with custom brand tokens
- [x] Google Fonts integrated (Playfair Display + Inter)
- [x] Fixed glassmorphic navbar (desktop + mobile responsive drawer)
- [x] Luxury Hero section with Dr. Prachi Gaikwad profile badge
- [x] Clinic Philosophy / About section with stats
- [x] 3-column Services Grid with hover animations and WhatsApp CTAs
- [x] 4-column curated Social Media Feed with hover overlay
- [x] Persistent floating WhatsApp badge (bottom-right, bouncing, tooltip)
- [x] Detailed multi-column Footer (hours, contact, social, privacy links)
- [x] WhatsApp number updated to `919172486695` (+91 India)
- [x] Doctor name updated to `Dr. Prachi Gaikwad, MD Dermatology`
- [x] Unsplash image fallbacks for all images (via `onerror`)
- [x] `.env` file created for local secret management
- [x] `.gitignore` created (excludes `.env`)
- [x] GitHub Actions CI/CD pipeline created (`deploy.yml`)
- [x] Secret injection step in pipeline (WhatsApp, Instagram, Facebook)
- [x] `README.md` with project docs and secrets guide

---

## 🔜 Things NOT Yet Done (Pending / Future Agent Tasks)

- [ ] Install Git on this Windows machine
- [ ] Create a GitHub repository and push the code
- [ ] Add GitHub Repository Secrets (`WHATSAPP_NUMBER`, `INSTAGRAM_HANDLE`, `FACEBOOK_HANDLE`)
- [ ] Enable GitHub Pages with GitHub Actions as source
- [ ] Add real local images to `assets/images/` folder
- [ ] Update real clinic address, phone, and email in the footer section of `index.html`
- [ ] Update social media handles to real clinic handles if different from `auraderma`
- [ ] Consider adding a contact form or appointment request form section
- [ ] Consider adding Google Maps embed for clinic location
- [ ] Consider adding patient testimonials / reviews section
