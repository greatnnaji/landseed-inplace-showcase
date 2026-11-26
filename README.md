# LandSeed InPlace

**A platform that helps seniors plan and fund accessibility changes to their homes.**

Built for **LandSeed** (a nonprofit) through Carleton Blueprint, Feb to Oct 2026, with
image-generation improvements added in Nov 2026.
My role: **backend developer**. I wrote about 87% of the commits across 130+ merged pull requests.

> 🎥 **Video walkthrough:** [Watch on YouTube](https://www.youtube.com/watch?v=KVv6mC1x8lA)
>
> The video was recorded before the image-generation update below, so the AI renders on
> this page look better than the ones in the video.

*All screenshots use test accounts and made-up data. The source code belongs to LandSeed
and isn't public, so this page shows what the system does and how it works.*

---

## What it does

A senior (or their caregiver) fills in an intake form and uploads photos of the space that
needs work, like a bathroom, a staircase or a front porch. The platform then:

1. **Shows them the result.** AI generates a picture of their own space with the
   modification added, like a ramp, stair lift, grab bars or walk-in tub.
2. **Estimates the cost.** It prices each item from real retail product data rather than
   a fixed price list, and offers economy, standard and premium tiers.
3. **Finds grants.** AI searches for municipal, provincial and national grants that fit
   the senior's situation, and pre-fills the application PDF.
4. **Keeps everything auditable.** Every estimate, price, AI output and grant decision is
   saved with the model, prompt and data sources used, so staff can see exactly why the
   system said what it said.

Staff get an advisor panel to review flagged projects, override AI results (the AI's
original output is kept for the audit trail) and export a package for the contractor.

---

## ✨ Updated since recording: better AI renders

![Original photo, the render shown in the video, and the render after the fix](assets/image-gen/porch-ramp-before-vs-after-fix.jpg)

**Before the fix**, the AI redrew the whole scene from scratch. The ramp was there, but the
house changed: the steps disappeared, the porch was reshaped and the details were invented.
That isn't useful to a senior who wants to see *their* home.

**After the fix**, the AI edits the actual photo. The house stays the same and only the
modification is added.

### What I changed

- **Two-step pipeline: plan, then edit.** A vision model first looks at the photo and
  works out where each modification should go, and whether it makes sense at all (it
  won't put a stair lift in a kitchen). An image-editing model then makes only those
  changes to the original photo.
- **Moved to a newer image model.** The old model was retired by OpenAI in Oct 2026, so
  the upgrade was needed anyway.
- **Tested it before shipping.** I ran 11 different photos (bathrooms, stairs, porches,
  hallways, kitchens) through each option and compared the results side by side:
  - Edit masks (telling the model exactly which area to change) made results *worse* with
    the new models, so they're off by default but kept in the code for future models.
  - Medium and high quality looked the same at normal size, so medium is the default.
    It's faster and cheaper (about $0.05 and 30 seconds per render).
  - Renders are saved as WebP, which cut storage by about 92% with no visible loss.
- **Cost tracking.** Each render records what it cost (planning plus editing) in the
  audit trail.

### More results (current version)

| | |
|---|---|
| ![Stair lift](assets/image-gen/interior-stairs-hall.jpg) | ![Stair lift on a winding staircase](assets/image-gen/interior-stairs-winding.jpg) |
| **Stair lift + handrail** | **Stair lift on a curved staircase** |
| ![Porch ramp](assets/image-gen/exterior-porch-steps-wide.jpg) | ![Walk-in shower](assets/image-gen/bathroom-dated-tub.jpg) |
| **Wheelchair ramp** | **Tub replaced with a walk-in shower + grab bars** |
| ![Walk-in tub and raised toilet](assets/image-gen/bathroom-cramped-toilet-tub.jpg) | ![Walk-in tub](assets/image-gen/bathroom-toilet-tub.jpg) |
| **Walk-in tub + raised toilet with grab bars** | **Walk-in tub + raised toilet** |

### In the app

Seniors see their original photo next to the AI version, with a slider to compare them.

![Side-by-side and slider view in the app](assets/app/visual-stairlift-side-by-side.png)

---

## How it works

![System architecture](assets/architecture.png)

The web app never waits on AI. When a senior submits, the app saves the photos, puts the
slow work on a queue and responds right away. A background worker then scans the uploads
for viruses, analyzes the photos, generates the renders, prices the estimate and searches
for grants, saving every result together with its audit trail.

**Tech stack:** Next.js, TypeScript, PostgreSQL (Prisma), Redis + BullMQ, OpenAI
(vision, image editing, web search), SerpAPI, ClamAV, Cloudflare R2, Resend, Railway.
Tested with Jest and Playwright (154 test files across unit, integration and end-to-end).

---

## What I built

**Async pipeline and infrastructure**
- Job queues and an always-on worker process, so AI calls, pricing and virus scans
  never block a user.
- Virus scanning on every upload, with failed scans treated as final.
- Separate Redis connections for the web app (fail fast) and workers (retry patiently).
- Handed over the production database, storage and email to LandSeed's own accounts,
  with infrastructure and disaster-recovery docs.

**AI features**
- AI grant discovery using web search, with accuracy checks and an audit snapshot of the
  model, prompt and scoring version behind every result.
- AI image renders of the modified space (see above).
- AI photo analysis that flags projects for manual review when the photos don't match
  what was requested.

**Estimates and pricing**
- Real product pricing with economy, standard and premium tiers, plus fallbacks when
  price data is missing or unusual.
- Labor rate and call-out fee, estimate expiry and reactivation, and a full estimate
  audit trail.

**Admin tools**
- Staff can override AI results before or after an estimate. The AI's original is kept
  underneath for the audit trail.
- Manual review flags with instant alerts and a daily digest.
- Contractor export package generated when a project is approved.

**Security**
- Sign-up, email verification, password reset and password rules.
- Admin multi-factor authentication and database-backed admin roles.
- **Per-account login rate limiting** instead of per-IP. Seniors in the same retirement
  home often share one network, and per-IP limits would have locked them out because of
  each other's typos.
- Tamper-evident audit log, encrypted uploads, and account deletion with retention notices.

**Intake and grants**
- Saved intake drafts and submissions on someone else's behalf (for caregivers).
- Tagging which photo shows which modification.
- Pre-filled grant application and grant summary PDFs.

---

## Screenshots

<details>
<summary><b>Senior experience</b></summary>

| | |
|---|---|
| ![Dashboard](assets/app/dashboard-my-projects.png) | ![Project detail](assets/app/project-detail.png) |
| My Projects dashboard | Project details |
| ![Needs assessment](assets/app/intake-needs-assessment.png) | ![Photo upload](assets/app/intake-form-photos-floorplans.png) |
| Needs assessment | Photo and floor plan upload |
| ![Pricing tiers](assets/app/estimate-pricing-tiers.png) | ![Refined estimate](assets/app/estimate-refined-timeline.png) |
| Pricing tiers | Refined estimate and timeline |
| ![Decision](assets/app/estimate-decision-and-questions.png) | ![Documents](assets/app/documents-upload.png) |
| Accept or decline, ask questions | Supporting documents for grants |
| ![Ramp render](assets/app/visual-ramp-side-by-side.png) | ![Slider](assets/app/visual-stairlift-overlay.png) |
| Ramp render | Before/after slider |

</details>

<details>
<summary><b>Staff advisor panel</b></summary>

| | |
|---|---|
| ![Analytics](assets/app/admin-advisor-panel-analytics.png) | ![Projects](assets/app/admin-advisor-panel-projects.png) |
| Automation and pricing accuracy | All projects |
| ![Flagged](assets/app/admin-analytics-flagged-projects.png) | |
| Projects flagged for review | |

</details>

<details>
<summary><b>Sign-in and account</b></summary>

| | |
|---|---|
| ![Sign in](assets/app/signin-desktop.png) | ![Sign up](assets/app/signup-desktop.png) |
| Sign in | Sign up |
| ![Forgot password](assets/app/forgot-password-desktop.png) | ![Sign in on mobile](assets/app/signin-mobile.png) |
| Password reset | Mobile |

</details>

---

Photo credits are in [assets/SOURCES.md](assets/SOURCES.md).
