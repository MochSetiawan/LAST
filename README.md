# KrakenPot.net

A modern, mobile-first React frontend for a hotspot and mini ISP service. Built with Vite, React, and Tailwind CSS.

## Features

### Landing Page
- Hero section with conversion-focused CTAs
- Problem section highlighting pain points
- Value proposition section
- Pricing section with 3 tiers (Basic, Pro, Ultra)
- FAQ section with accordion
- Call-to-action sections
- Responsive design

### Login Page
- Lightweight hotspot portal UI
- Username/Voucher input
- Connection status display
- Remaining time indicator

### Payment Page
- Package selection with multiple durations
- Multiple payment methods (QRIS, Bank Transfer, Cash)
- 15-minute countdown timer
- Payment status simulation

### User Dashboard
- Account status display
- Current plan information
- Usage statistics
- Quick action buttons
- Support contact

## Tech Stack

- **React** (via Vite)
- **Tailwind CSS** for styling
- **React Router** for navigation
- **Google Fonts** (Inter)
- No backend (mock data only)

## Installation

```bash
npm install
```

## Development

```bash
npm run dev
```

The application will be available at `http://localhost:5173/`

## Build

```bash
npm run build
```

The production-ready files will be in the `dist` directory.

## Preview Production Build

```bash
npm run preview
```

## Project Structure

```
src/
├── components/        # Reusable components
│   ├── Button.jsx
│   ├── FAQItem.jsx
│   ├── Footer.jsx
│   ├── Navbar.jsx
│   └── PricingCard.jsx
├── pages/            # Page components
│   ├── DashboardPage.jsx
│   ├── LandingPage.jsx
│   ├── LoginPage.jsx
│   └── PaymentPage.jsx
├── data/             # Mock data
│   ├── faq.js
│   └── pricing.js
├── App.jsx           # Main app with routing
├── index.css         # Global styles
└── main.jsx          # Entry point
```

## Color Palette

- Soft white: `#FFFFFF`, `#F8FAFC`
- Light blue: `#3B82F6`, `#60A5FA`, `#DBEAFE`

## Pages

- `/` - Landing page
- `/login` - Login/portal page
- `/payment` - Payment page
- `/dashboard` - User dashboard

## License

© 2026 KrakenPot.net. All rights reserved.

