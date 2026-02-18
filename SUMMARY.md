# Web Profile — Conversation Summary

## Overview
Professional showcase website for **Nguyen Duc Long**, Solution Architect at Techcombank. Built as a single self-contained `index.html` file with embedded CSS and vanilla JavaScript.

## Design Decisions
- **Theme:** Dark & modern with teal-blue accent (`#00b4d8`)
- **Font:** Inter (Google Fonts)
- **Animations:** CSS fade-in-up triggered by Intersection Observer
- **Responsive:** Mobile-first with breakpoints at 768px and 1024px
- **Icons:** Unicode characters (no external icon libraries)
- **Profile Photo:** `profileLong.jpg` — displayed with circular crop and accent glow border

## Website Sections
1. **Fixed Navigation** — semi-transparent bar with backdrop blur, hamburger menu on mobile
2. **Hero** — full viewport, photo, name, title, tagline, CTA buttons
3. **About** — professional summary + fact cards (Location, Experience, English, Volunteer)
4. **Experience Timeline** — 5 major companies, no dates/durations shown:
   - Techcombank — Solution Architect
   - IFIS Singapore — Senior IT Consultant (Remote)
   - Military Bank (MB) — Solution Architect, Transformation Office
   - Ascend Tech — Fullstack Java Developer
   - Viettel Software — Java Developer
5. **Products** — 4 product cards:
   - AI OPS — AI-based operations platform
   - Car Management System — vehicle fleet management
   - E-Visa Management System — visa processing for travel companies
   - Customer Service Chatbot — automated customer support
6. **Skills** — Backend, Frontend, DevOps, Database categories with pill tags
7. **Education** — Hanoi University of Technology, Genetic Computer School
8. **Contact** — Email + LinkedIn buttons
9. **Footer**

## Privacy Rules
The following information is **excluded** from the website:
- Birth year / date of birth
- Phone number
- Full address (only "Hanoi, Vietnam" shown)
- Specific employment dates and durations
- Minor companies (FES, Blackberry, Nhu Anh Fashion, Mitrais, Castis)

## Source Files
- `index.html` — the complete website (HTML + CSS + JS)
- `profileLong.jpg` — professional headshot
- `image.png` — casual photo (not used on website)
- `NguyenDucLong_CV.md` — full CV source data
- `myproducts.md` — product listing
- `requirement.md` — original requirements

## Tech Stack
- Single HTML file, no build tools
- Google Fonts CDN (only external dependency)
- Vanilla JavaScript (Intersection Observer, smooth scroll, mobile menu)
