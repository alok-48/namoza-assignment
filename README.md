# Namoza Assignment

## Project Overview

This repository contains a marketing and product assignment for OrthoNow. It includes a completed GTM event schema for task 1, a mobile-first landing page for task 2, and an integration design document for task 3.

## Folder Structure

- `task-1/`
  - `gtm-event-schema.md`
- `task-2/`
  - `index.html`
  - `pagespeed-mobile.png`
- `task-3/`
  - `integration-design.md`

## How to Run

Open `task-2/index.html` in a browser. The page is self-contained and does not require npm, external libraries, or a build step.

## Task Summary

### Task 1
Completed and preserved in `task-1/gtm-event-schema.md`.

### Task 2
Built a production-quality landing page in `task-2/index.html` with:
- semantic HTML5 structure using `header`, `main`, `section`, `form`, and `footer`
- inline responsive CSS and mobile-first layout
- hero section, trust indicators, benefit cards, consultation form, and thank-you state
- client-side validation for name and 10-digit phone
- GTM `dataLayer.push` on successful submission
- thank-you message display without page reload

### Task 3
Designed an end-to-end integration in `task-3/integration-design.md` covering:
- landing page to backend/API flow
- HubSpot CRM contact lookup and deduplication by phone
- Karix WhatsApp Business API confirmation
- Google Ads conversion tracking
- failure points, retry strategy, queueing, monitoring, and SLA considerations
