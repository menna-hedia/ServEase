

# ServEase

**A service marketplace that connects customers with verified home & office service providers in Egypt.**

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)

</div>

![ServEase landing page](docs/screenshots/landing-hero.png)

## About

ServEase is a graduation project. Customers post service requests (electrician, plumber, carpenter, painter, cleaning, AC technician, mechanic, internet tech) and verified providers accept, counter-offer, or refuse them. An admin panel handles provider approval and platform management.

This repository is the **frontend**. It talks to a separate NestJS + MongoDB backend.

## Features

**Customer**
- Browse services and providers by category and location
- Create requests, track their status, and review providers
- Broadcast requests: post an open request and compare offers from several providers
- Profile with image upload, public profile pages, in-app chatbot

**Provider**
- Sign up with national ID upload, then wait for admin approval (route-guarded until approved)
- Incoming requests, accept / counter-offer / refuse on broadcasts
- Fixed or hourly pricing per request (`paymentMode`)
- Calendar, billing page with Paymob checkout

**Admin**
- Separate login and dashboard
- Approve or reject providers
- Manage customers, providers, services, requests and other admins

**General**
- Role-based route guards (Customer / Provider / Admin)
- OTP email verification, forgot / change password
- Form validation with React Hook Form + Zod
- Real-time chat via Socket.IO
- Responsive UI

## Screenshots

### Landing page

| Features | Popular services |
|---|---|
| ![Features](screenshots/features.png) | ![Popular services](screenshots/services.png) |

### Authentication

| Sign in |---|
|---|---|
| ![Customer sign in](screenshots/signin.png) | ![Provider sign up](/screenshots/signin2.png) |

| Provider sign up | Admin login |
|---|---|
| ![Provider sign up](docs/screenshots/signup-provider.png) | ![Admin login](docs/screenshots/admin-login.png) |

| Forgot password | Email OTP verification |
|---|---|
| ![Forgot password](docs/screenshots/forgot-password.png) | ![OTP verification](docs/screenshots/verify-otp.png) |

### Provider onboarding & payments

| Pending admin approval | Payment successful | Payment failed |
|---|---|---|
| ![Pending approval](docs/screenshots/pending-approval.png) | ![Payment success](docs/screenshots/payment-success.png) | ![Payment failed](docs/screenshots/payment-failed.png) |


## Tech Stack

| Area | Tools |
|---|---|
| Framework | React 18, TypeScript, Vite 6 |
| Styling | Tailwind CSS 4, Radix UI (shadcn/ui-style components), MUI Icons, Lucide |
| Routing | React Router 7 |
| Forms | React Hook Form, Zod |
| Real-time | Socket.IO client |
| UI extras | Recharts, Motion, Sonner, Embla Carousel |
| Payments | Paymob |
| Backend (separate repo) | NestJS, MongoDB (Mongoose) |

## Project Structure

```
src/
├── app/
│   ├── api/            # shared API types
│   ├── components/
│   │   ├── layout/     # navbars, sidebar, footer
│   │   ├── shared/     # chatbot, image upload
│   │   └── ui/         # reusable UI components
│   ├── pages/
│   │   ├── auth/       # sign in, sign up, OTP, password
│   │   ├── customer/   # home, services, requests, broadcast, profile
│   │   ├── provider/   # home, requests, calendar, billing, broadcast
│   │   ├── admin/      # dashboard, approvals, management pages
│   │   └── shared/     # guards, public profiles, services actions
│   ├── services/       # auth and location services
│   └── App.tsx         # routes
├── styles/
└── main.tsx
```

Each page folder keeps its UI (`Page.tsx`) next to its API calls (`PageActions.ts`).

## Getting Started

**Prerequisites:** Node.js 18+ and npm.

```bash
# 1. Clone
git clone https://github.com/YOUR-USERNAME/ServEase.git
cd ServEase

# 2. Install
npm install

# 3. Environment variables
cp .env.example .env
# then set VITE_SOCKET_URL to your backend URL

# 4. Run
npm run dev
```

The app runs on `http://localhost:5173`. In development, requests to `/api/*` are proxied to the backend (see `vite.config.ts`).

### Environment variables

| Variable | Description |
|---|---|
| `VITE_SOCKET_URL` | Backend URL used by the Socket.IO chatbot connection |

### Scripts

| Command | What it does |
|---|---|
| `npm run dev` | Start the dev server |
| `npm run build` | Production build into `dist/` |

## Deployment

Deployed on Vercel. `vercel.json` rewrites `/api/*` to the backend and sends all other routes to `index.html` for client-side routing.

## Roadmap

- [ ] Arabic / RTL support
- [ ] Automated tests
- [ ] Fix remaining TypeScript strict-mode warnings

## Author

**Menna** — Software Engineering student, frontend / full-stack developer.