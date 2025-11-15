# Phase 1 — Features & UX Requirements

## Purpose
This document lists the product features prioritized for the Minimum Viable Product (MVP) and later phases, with acceptance criteria, UI/UX implications and dependencies.

---

## Priority legend
- **MUST** — required for MVP / Phase 2 start  
- **SHOULD** — high value but can be deferred if needed  
- **MAY** — nice-to-have, optional

---

## MUST-HAVE FEATURES (MVP)
1. **Simple Onboarding / Welcome Screen**
   - Description: One-screen intro with main CTA: "Start assessment".
   - Acceptance criteria:
     - Loads within 2s on 3G (text-only).
     - Single clear CTA visible without scrolling on 360px width.
     - Local language toggle visible.
   - UI Notes: Large heading, single primary button, short 1-line description, skip/continue options.
   - Dependencies: None.

2. **Skill Assessment (Step-by-step)**
   - Description: Multi-step, single-question-per-screen assessment (5–8 questions).
   - Acceptance criteria:
     - User can complete entire assessment in ≤8 taps.
     - Progress indicator visible (e.g., "Question 2 of 6").
     - Each screen has single primary CTA; tap target ≥44px.
   - UI Notes: Use icons + short copy, radio/tap choices, big buttons, audio playback option placeholder.
   - Dependencies: Backend endpoint for storing responses (Person 2) — if unavailable, store locally (localStorage) and export later.

3. **Profile (Minimal)**
   - Description: Lightweight profile with name, village, primary phone, and preferred language.
   - Acceptance criteria:
     - Editable screen with max 5 fields.
     - Validation for phone number; save works offline (queue to sync).
   - UI Notes: Inline labels, local-language placeholders.
   - Dependencies: None for prototype; backend API optional.

4. **Matching Results (Basic)**
   - Description: After assessment show 3 suggested skills and nearest training centers with single CTA for contact.
   - Acceptance criteria:
     - Results load within 3s on 3G (text + small icon).
     - Each result shows skill name, one-line reason, and one contact CTA (Call/WhatsApp).
   - UI Notes: Card design, clear CTAs, prefer WhatsApp/contact link for low friction.
   - Dependencies: Mock data from Person 2 (if backend not ready use static JSON).

5. **Contact / Apply CTA**
   - Description: Simple action to contact training (call, WhatsApp, or in-app message).
   - Acceptance criteria:
     - Call and WhatsApp buttons open respective apps on device.
     - In-app message shows fallback text with phone number if external app blocked.
   - UI Notes: Visible, consistent placement on result cards.
   - Dependencies: None.

6. **Low-bandwidth & Offline Fallback**
   - Description: App must render essential screens without heavy assets; local caching for in-progress assessments.
   - Acceptance criteria:
     - First-screen usable with no images and minimal scripts.
     - Partially completed assessment saved in `localStorage` and restored if app reopened.
   - UI Notes: Skeletons and retry affordances.
   - Dependencies: Frontend implementation only.

---

## SHOULD-HAVE FEATURES (Phase 2+)
1. **Local Language Audio Guidance**
   - Short audio prompts for each assessment question.
   - Acceptance: Audio plays within 2s; user can replay and mute.
   - Dependency: Audio assets and translations.

2. **Simple Maps / Location Suggestion**
   - Show approximate distance to training centers.
   - Acceptance: Opens native maps; fallback to text directions.
   - Dependency: Geolocation permission; training center coordinates.

3. **Basic Analytics Dashboard (Read-only)**
   - For field staff: completion rates and drop-offs (Chart.js placeholder).
   - Acceptance: Shows completion % and top drop-off step.
   - Dependency: Aggregated data from backend.

4. **SMS/WhatsApp Enrollment Fallback**
   - For feature-phone users: allow sending a prefilled message to register.
   - Acceptance: Prefill works and user can send via SMS/WhatsApp.
   - Dependency: Template messages, telecom constraints.

---

## MAY-HAVE FEATURES (Future)
- Offline content sync for training materials.
- Social proof (testimonials, success stories).
- Multi-account / guardian access.
- Multi-lingual UI switcher stored by user.

---

## UX & UI REQUIREMENTS (global)
- Mobile-first (base 360px). All screens must be usable on 320–414px widths.
- Font-size base ≥16px for body copy; headings larger.
- Tap targets ≥44px. Buttons full-width when primary.
- Plain language: max 10–12 words per screen prompt.
- Contrast must aim for WCAG AA (text & controls).
- One primary CTA per screen; secondary actions minimal.
- Minimal scrolling: keep key actions above the fold on 360px.

---

## Accessibility Acceptance (applies to MUST features)
- All interactive elements must have accessible names/labels (aria-*).
- Logical focus order and visible focus state for keyboard navigation.
- Images & icons must have alt text or accessible labels.
- Forms must provide inline validation with simple messages.

---

## Testing & Acceptance (how we'll verify)
- Manual test on 3 real low-end Android devices or emulator set to 3G:
  - Onboarding loads and CTA visible.
  - Assessment completes end-to-end and saves progress.
  - Results display and contact CTA works.
- Usability test with 5 users:
  - At least 4 of 5 can start assessment without assistance.
  - At least 3 of 5 complete 3 questions without help.
- Performance:
  - Home screen Time-To-Interactive under 5s on 3G with Tailwind CDN (prototype).

---

## Dependencies & Notes for Handoff
- Person 2 (Backend): API specification for assessment submission and matching results.
- Person 3 (Data/Operations): List of training centers (CSV) with basic fields (name, contact, coordinates, categories).
- If backend is delayed, use local JSON mocks and clearly mark them as mock endpoints.

---
