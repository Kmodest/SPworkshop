# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repo Is

This is a **documentation-only** repository containing self-guided workshop materials. There is no application code, build system, or tests.

## Contents

- **`WORKSHOP.md`** — Example workshop for the LTAD Coach Tools apps (SplitPro, StridePro, HurdlePro). Used as the formatting template for all workshops.
- **`SP-WORKSHOP.md`** — Social Pullup workshop for TestFlight testers and demo users. Covers the full app: event creation, discovery, RSVPs, 1on1 meets, subscriptions, Apple Watch.
- **`screenshots/`** — Screenshot assets organized by app section (auth, profile, create, discover, events, chat, meets, home, subscriptions, watch). Referenced by markdown image links in the workshop files.

## Workshop Format Conventions

All workshops follow the same structure established in `WORKSHOP.md`:

- **Fictional personas** that exercise different user roles/tiers across scenarios
- **Numbered step-by-step instructions** with exact tap targets in bold (e.g., "Tap **+ Add Athlete**")
- **"What you should see"** blocks after each action sequence describing expected UI state
- **Teaching moments** in bold explaining the "why" behind features
- **Checkpoints** as blockquotes (`>`) to verify state before moving on
- **Screenshot placeholders** using `![alt text](screenshots/section/filename.png)` — filenames must match exactly (case-sensitive)
- **Quick reference cards** as summary tables
- **Troubleshooting table** with Problem / Likely Cause / Fix columns
- **Glossary** of app-specific terms
- **Feedback section** with 4 standard questions

## Related Projects

- **Social Pullup app source:** `/Users/Modest/Documents/Social Pullup/` — iOS app (SwiftUI, Firebase). See its `CLAUDE.md` for app architecture, bundle IDs, API keys, subscription tiers, and cloud functions.
- **LTAD Coach Tools:** SplitPro, StridePro, HurdlePro — web apps referenced in the example workshop.

## Key Details (Social Pullup Workshop)

- **TestFlight link:** `https://testflight.apple.com/join/buqd1CF7`
- **Subscription prices** are verified against `SubscriptionManager.swift` in the app source — if prices change there, update the tier comparison table in `SP-WORKSHOP.md`
- **Screenshot filenames** are listed in the workshop's image references — 37 total across 10 subdirectories
