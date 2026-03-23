# Ripple — Social App (Step 1)

A clean, modern social app built with Next.js, React, and TypeScript.

## Stack

- **Next.js 14** (Pages Router)
- **React 18** + **TypeScript**
- **CSS Modules** for scoped styling
- **Google Fonts** — DM Sans + Lora

## Design

- Soft blue / teal color palette with CSS variables
- Sticky frosted-glass navbar
- Card-based content layout
- Smooth page fade-in animation
- Responsive grid layouts

## Pages

| Route | Description |
|-------|-------------|
| `/` | Home feed with posts + sidebar |
| `/events` | Event cards with RSVP buttons |
| `/posts` | Community posts grid |
| `/profile` | User profile with stats & activity |

## Project Structure

```
src/
├── components/
│   ├── Card.tsx / Card.module.css
│   ├── Layout.tsx / Layout.module.css
│   └── Navbar.tsx / Navbar.module.css
├── pages/
│   ├── _app.tsx
│   ├── _document.tsx
│   ├── index.tsx / index.module.css
│   ├── events.tsx / events.module.css
│   ├── posts.tsx / posts.module.css
│   └── profile.tsx / profile.module.css
└── styles/
    └── globals.css
```

## Getting Started

```bash
npm install
npm run dev
```

Then open [http://localhost:3000](http://localhost:3000).
