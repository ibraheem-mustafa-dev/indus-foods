# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Website design project for **Indus Foods Ltd** — a Birmingham-based ethnic food wholesaler (est. 1962, £15.3M turnover, 5,000+ customers). Built by Small Giants Studio.

This repository contains **design mockups and research documentation**, not a deployable codebase. The actual website is being built on WordPress (Astra theme + Spectra blocks + SureForms) and hosted on Hostinger.

**Test site:** https://lightsalmon-tarsier-683012.hostingersite.com/

## Repository Contents

| File | Purpose |
|---|---|
| `Indus-Foods-Food-Service-V3-With-Images.html` | Static HTML mockup of the Food Service page (V3 design) — the template for all four service pages |
| `Indus-Foods-Trade-Application-V2.html` | Static HTML mockup of the trade account application page (V2 design, multi-step form) |
| `Indus-Foods-Website-Research-Updated-V2V3.md` | Full research document: company intel, competitive analysis, design rationale, implementation notes |
| `Current State of Images In Drafts` | Notes on which images are real vs placeholder in the mockups |
| `Draft Page Image Info` | Detailed image placement requirements and photography priority list |
| `Indus Foods Test Site URL.md` | Link to the live Hostinger test site |

## Design System (CSS Variables)

Both HTML mockups share identical design tokens:

```css
--navy: #1A3A5C       /* Primary brand colour, header, section backgrounds */
--navy-dark: #0F2640   /* Darker navy for gradients */
--gold: #D4A843        /* Accent colour, CTAs, highlights */
--gold-light: #F5E6C4  /* Light gold for hover states */
--off-white: #F8F7F4   /* Page background (trade app) */
--green: #2E7D4F       /* Submit button, success states */
--whatsapp: #25D366    /* WhatsApp CTA buttons */
```

**Fonts:** DM Serif Display (headings) + DM Sans (body), loaded from Google Fonts.

## Architecture: Service Page Template

One template serves all four service pages (Food Service, Manufacturing, Retail, Wholesale). Only four elements change per page:

1. **Hero headline and sub-headline** — different value proposition per audience
2. **Benefit cards** — different pain points/solutions per customer type
3. **Featured product categories** — catering sizes vs bulk specs vs retail packs vs pallet loads
4. **Testimonial** — from a relevant customer type

Everything else (trust bar, heritage strip, process section, delivery info, brands strip, certifications, final CTA) stays identical across all four pages.

## Trade Application Form: 4-Step Structure

Built with SureForms on WordPress. Steps:

1. **About You** — personal info, low-friction entry (5 fields max)
2. **Business Details** — VAT/CRN optional with sole-trader-friendly language
3. **Account Preferences** — visual product category tiles, delivery/payment preferences
4. **Review & Submit** — summary with edit buttons, file upload, T&Cs/GDPR

Sticky sidebar with social proof, benefits checklist, and WhatsApp CTA.

## Target WordPress Stack

- **Theme:** Astra (all by Brainstorm Force for seamless integration)
- **Page builder blocks:** Spectra
- **Forms:** SureForms (multi-step, conditional logic, file uploads, GDPR)
- **Ecommerce:** Handled by client's own sales software (not part of this build)

## Key Context for Future Sessions

- The HTML mockups are **design references for WordPress implementation**, not production code.
- Placeholder images are flagged with "📸 Replace with Indus Foods photography" labels.
- Testimonials in the mockups are **placeholders** — real ones needed from actual customers.
- Certification logos (BRC, Halal, SALSA, Unitas, FWD) shown as text — awaiting real logo files from client.
- Brand logos (Sanam, Shaan, Falak Rice, Lemon Tree, Leaf Green) also awaiting real files.
- The research document (V2V3.md) is the **single source of truth** for all design decisions and rationale.
