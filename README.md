# Nightingale — Discovery Studio

A responsive, local-only UI/UX prototype. Open `index.html` in a browser, or clone this repository and run `python3 -m http.server 8080`, then open http://localhost:8080. No package installation or API keys are required. All styles, scripts and visual assets are embedded in the self-contained HTML.

## Explore

Select one of three sample journeys (joint-family home, apartment, occupied renovation). The five chapters cover property passport, surroundings, existing layout, guided capture, household, lifestyle, rooms, kitchen/dining, Vastu/mandir vertical constraints, relationships, design DNA, materials, comfort, budget, priorities, decisions, verification and brief approval. Use desktop side navigation or the mobile Discover menu.

All data are illustrative and remain in memory until reload. Voice and capture are simulated; text notes are not interpreted by AI. Evidence status is not certified. Language selection demonstrates the control only; a fully translated interface is not implemented.

## Design direction

Warm ivory, stone, muted olive, charcoal, restrained serif headings. Desktop has a discovery sidebar and contextual notebook; mobile uses focused pages and bottom navigation. Architectural photographs are cropped from generated design references and are illustrative.

## 21st.dev handoff

These component references are candidates for future evaluation when porting into React/Tailwind. This prototype uses original HTML/CSS/JS equivalents; actual 21st.dev source components were not imported or verified. No competing third-party UI library is used.

- Steps: https://21st.dev/@adit-firdaus/components/steps
- Prompt Input: https://21st.dev/@aadixc0de/components/prompt-input
- File Upload: https://21st.dev/@clevision/components/file-upload
- Onboarding: https://21st.dev/@aadixc0de/components/onboarding

## Scope

This is a standalone design exploration, not a Next.js production project. No database, authentication, live AI, speech recognition, architectural calculations, CAD, rendering engine, payment integration or production deployment is included. Keep it isolated from existing Nightingale environments.

The repository was created with public visibility; change visibility in GitHub settings if private review is desired.
