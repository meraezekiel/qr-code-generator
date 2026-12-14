# Online QR: QR code generator

Make a styled QR code in three steps (**Compose → Style → Get**) with a live phone preview that shows what people will see when they scan it.

**Live:** https://qr-code-generator-rho-cyan.vercel.app

![QR code generator, step 1](docs/images/screenshot.png)

## Features

- **16 QR types** in four groups, with search:
  - Content: website, PDF, links page, video, images, audio
  - Business: vCard, business page, menu, coupon, app (App Store and Play Store links)
  - Social: Instagram, Facebook, WhatsApp, all your social links
  - Connect: WiFi
- **Live phone preview** for each type (website, menu, vCard, coupon, WiFi and more), updated as you type
- **Styling:** dot shapes, corner styles, colour palettes and your own logo in the middle
- **Download** as PNG, SVG, PDF or EPS
- **Sign in with Google**, and **email the QR code** to yourself
- PDF uploads are stored so the QR code can point to them
- URL checks before a code is made, so a typo doesn't end up printed

## Stack

| Part | Tech |
|---|---|
| App | React, TypeScript, Vite, Tailwind CSS |
| QR rendering | `qr-code-styling`, `qrcode`, `jsPDF` |
| Backend | Supabase: Google sign-in, Storage (PDF uploads), an Edge Function that emails the QR code through Resend |
| Hosting | Vercel |

## Run it

```bash
npm install
cp .env.example .env    # add your Supabase URL and anon key
npm run dev
npm run typecheck
npm run build
```

The generator works without Supabase. Google sign-in, PDF uploads and the email step need the setup in [SUPABASE_SETUP.md](SUPABASE_SETUP.md).

## Project layout

```
src/
  CreateQR/implementation/
    StepCompose/   pick a type and fill in its details
    StepStyle/     shapes, corners, colours, logo
    StepGet/       download formats, sign-in, email
    PhoneShell/    the live phone preview for each type
  lib/             QR rendering and export, PDF upload, URL checks, Supabase client
supabase/functions/send-qr-email/   Edge Function (Resend)
```
