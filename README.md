# 🎧 EXPRESS Frontend — Empathetic Peer-Listening Platform

[![Next.js](https://img.shields.io/badge/Next.js-16.1.7-black.svg?style=flat&logo=next.js)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19.2.3-61DAFB.svg?style=flat&logo=react)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6.svg?style=flat&logo=typescript)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4-38B2AC.svg?style=flat&logo=tailwind-css)](https://tailwindcss.com/)
[![Framer Motion](https://img.shields.io/badge/Framer_Motion-12-FF0055.svg?style=flat&logo=framer)](https://www.framer.com/motion/)
[![WebRTC](https://img.shields.io/badge/WebRTC-Real--Time%20Audio%2FVideo-333333.svg?style=flat&logo=webrtc)](https://webrtc.org/)
[![Vercel](https://img.shields.io/badge/Deployed-Vercel-black.svg?style=flat&logo=vercel)](https://express-frontend-weld.vercel.app/)

> Modern, accessible, and high-performance Web application for **EXPRESS** — an anonymous empathetic peer-listening platform. Built with Next.js 16 App Router, React 19, Tailwind CSS v4, WebRTC peer-to-peer audio/video streaming, and STOMP WebSocket communication.

---

## 🌐 Live Production URL

- **Production App**: [https://express-frontend-weld.vercel.app](https://express-frontend-weld.vercel.app)

---

## 📑 Table of Contents

- [Key Features](#-key-features)
- [Architecture & Tech Stack](#-architecture--tech-stack)
- [Project Structure](#-project-structure)
- [Application Pages & Routes](#-application-pages--routes)
- [Real-Time WebRTC & WebSocket Contexts](#-real-time-webrtc--websocket-contexts)
- [Environment Configuration](#-environment-configuration)
- [Getting Started & Local Development](#-getting-started--local-development)
- [Vercel Deployment & Proxy Setup](#-vercel-deployment--proxy-setup)
- [Security & Privacy](#-security--privacy)
- [Authors & License](#-authors--license)

---

## 🚀 Key Features

### 1. User Experience
- **Anonymous Empathetic Listening**: Connect with verified, compassionate listeners in seconds.
- **Smart Mood & Tag Selection**: Match with listeners tailored to specific emotions (*Stressed*, *Anxious*, *Neutral*, *Good*) and support topics.
- **Crystal-Clear WebRTC Audio/Video**: Low-latency, peer-to-peer encrypted calls with in-call mute, video toggle, and duration timers.
- **Fair Billing Experience**: Live duration tracking with billing clock initiated strictly after media connectivity is verified.
- **Integrated Wallet with Razorpay**: Seamless credit top-ups using UPI, Cards, and Net Banking.
- **Post-Session Rating & Feedback**: Rate listeners and submit reviews analyzed by AI for sentiment and service quality.

### 2. Listener Workspace
- **Online/Offline Availability Toggle**: Real-time status switch with immediate match queue enrollment.
- **Incoming Call Dispatch Popup**: Real-time STOMP WebSocket alert with ringtone and accept/decline actions.
- **Live Empathetic Prompts**: AI suggestions and safety crisis alerts powered by Gemini / OpenAI during sessions.
- **Earnings & Payout Requests**: Track per-minute earnings and submit withdrawals via UPI or Direct Bank Transfer (NEFT/IMPS).
- **Review & Reputation Log**: View feedback scores and ratings from past callers.

### 3. Safety, Moderation & Admin Control
- **In-Call Listener Flagging**: Report inappropriate behavior or abuse instantly.
- **Full Admin Portal**: Real-time platform revenue metrics, listener standing management, flag incident review, anomaly detection, and double-entry transaction audits.

---

## 🏗️ Architecture & Tech Stack

```
┌────────────────────────────────────────────────────────────────────────┐
│                        Next.js 16 App Router                           │
│                                                                        │
│   ┌───────────────────────┐                  ┌──────────────────────┐  │
│   │   App Route Pages     │                  │  Context Providers   │  │
│   │  /dashboard, /call,   │◄─────────────────┤  CallContext         │  │
│   │  /admin, /listener-*  │                  │  ListenerSocketCtx   │  │
│   └───────────┬───────────┘                  └──────────┬───────────┘  │
│               │                                         │              │
│               ▼                                         ▼              │
│   ┌───────────────────────┐                  ┌──────────────────────┐  │
│   │  Components & Modals  │                  │  WebRTC + STOMP API  │  │
│   │  IncomingCallPopup,   │                  │  RTCPeerConnection,  │  │
│   │  Hero, AuthGuard, etc.│                  │  @stomp/stompjs      │  │
│   └───────────┬───────────┘                  └──────────┬───────────┘  │
└───────────────┼─────────────────────────────────────────┼──────────────┘
                │                                         │
                ▼                                         ▼
   HTTPS REST Requests (/api/*)              WSS WebSocket STOMP (/ws/*)
                │                                         │
                └────────────────────┬────────────────────┘
                                     │ (Vercel Proxy Rewrites)
                                     ▼
                      ┌─────────────────────────────┐
                      │    Render Backend Server    │
                      │  (Spring Boot 3.5 on Java21)│
                      └─────────────────────────────┘
```

| Layer | Technology | Description |
| :--- | :--- | :--- |
| **Framework** | Next.js 16.1.7 (App Router) | Server-rendered & client-rendered hybrid React framework |
| **UI Library** | React 19.2.3 | Modern React with hooks, contexts, and concurrent mode |
| **Language** | TypeScript 5 | Full static type safety across API models and components |
| **Styling** | Tailwind CSS v4 | Utility-first, zero-runtime responsive stylesheet |
| **Animations** | Framer Motion 12 | Smooth UI transitions, modals, and micro-interactions |
| **Real-Time** | `@stomp/stompjs` & `sockjs-client` | STOMP messaging over WebSocket with SockJS fallback |
| **P2P Streaming** | Native WebRTC APIs | Low-latency audio/video media exchange |
| **Payments** | Razorpay Standard Checkout | Dynamic script integration for wallet recharge |

---

## 📁 Project Structure

```
express-frontend/
├── public/                    # Static assets, icons, logos
├── src/
│   ├── app/                   # Next.js 16 App Router pages
│   │   ├── admin/             # Admin panel (Metrics, moderation, logs)
│   │   ├── call/              # WebRTC video/audio call room
│   │   ├── dashboard/         # User dashboard (Matching, balance, mood)
│   │   ├── forgot-password/   # Forgot password email entry
│   │   ├── history/           # Caller session history
│   │   ├── listener/          # Listener redirection / landing
│   │   ├── listener-dashboard/# Listener main portal & status toggle
│   │   ├── listener-history/  # Listener past calls log
│   │   ├── listener-profile/  # Listener profile & settings
│   │   ├── listener-reviews/  # Listener feedback log
│   │   ├── listener-tags/     # Listener expertise tags configuration
│   │   ├── listener-withdraw/ # Listener payout withdrawal form
│   │   ├── login/             # Login page (Email/Password + Google)
│   │   ├── recharge/          # Wallet recharge with Razorpay
│   │   ├── reset-password/    # Password reset with OTP
│   │   ├── signup/            # 2-step OTP registration
│   │   ├── user-profile/      # User profile & password settings
│   │   ├── user-tags/         # User interest tags & mood selector
│   │   ├── verify-otp/        # OTP verification page
│   │   ├── globals.css        # Tailwind CSS v4 & custom design tokens
│   │   ├── layout.tsx         # Root layout with global context providers
│   │   └── page.tsx           # High-converting marketing landing page
│   ├── components/            # Reusable UI components
│   │   ├── AuthGuard.tsx      # Route guard verifying JWT & roles
│   │   ├── IncomingCallPopup.tsx # Global floating call alert modal
│   │   └── landing/           # Landing page sections (Hero, Navbar, data)
│   ├── context/               # Global state contexts
│   │   ├── CallContext.tsx    # Active call state & WebRTC signaling
│   │   └── ListenerSocketContext.tsx # STOMP connection for incoming calls
│   └── services/
│       └── api.ts             # Centralized typed HTTP API client
├── eslint.config.mjs          # ESLint code quality configuration
├── next.config.ts             # Next.js compiler & headers configuration
├── package.json               # Dependencies & scripts
├── tsconfig.json              # TypeScript compilation configuration
├── vercel.json                # Vercel proxy rewrites for backend API & WS
└── DOCUMENTATION.md           # Comprehensive frontend technical guide
```

---

## 🗺️ Application Pages & Routes

| Path | Purpose | Role / Access |
| :--- | :--- | :--- |
| `/` | Landing page explaining EXPRESS benefits and anonymous support | Public |
| `/login` | User/Listener login with Google Sign-In support | Public |
| `/signup` | 2-step OTP verification signup | Public |
| `/verify-otp` | Account activation OTP entry | Public |
| `/forgot-password` | Password recovery request | Public |
| `/reset-password` | Reset password using email OTP | Public |
| `/dashboard` | User dashboard: find listener, log mood, view balance | `USER` |
| `/call` | WebRTC audio/video call room with live controls | `USER`, `LISTENER` |
| `/recharge` | Razorpay wallet recharge checkout | `USER` |
| `/user-tags` | Configure user emotional tags & current mood | `USER` |
| `/history` | User session and call records | `USER` |
| `/listener-dashboard` | Listener workplace, online toggle, earnings preview | `LISTENER` |
| `/listener-tags` | Listener expertise & topics selection | `LISTENER` |
| `/listener-reviews` | Listener feedback & rating statistics | `LISTENER` |
| `/listener-withdraw` | Payout request interface (UPI/Bank) | `LISTENER` |
| `/admin` | Administration hub for users, flags, reviews, & ledger | `ADMIN` |

---

## ⚡ Real-Time WebRTC & WebSocket Contexts

### 1. `ListenerSocketContext.tsx`
- Connects automatically when a listener logs into the application.
- Establishes a STOMP over SockJS connection to `/ws`.
- Subscribes to `/topic/listener/{listenerId}` to intercept incoming call alerts.
- Mounts `<IncomingCallPopup />` globally, enabling ringtone playback and one-click answering from any page.

### 2. `CallContext.tsx`
- Controls session lifecycle state (`idle`, `ringing`, `connecting`, `connected`, `ended`).
- Initializes WebRTC `RTCPeerConnection` with public Google STUN servers (`stun:stun.l.google.com:19302`).
- Negotiates media stream tracks (mic/camera) and manages SDP Offer/Answer exchanges.
- Calls `/api/sessions/{id}/connected` immediately once media begins flowing to synchronize billing timers.

---

## ⚙️ Environment Configuration

Create a `.env.local` file in the root directory for local development:

```env
# Backend REST & WebSocket Base URL (Leave empty if using Vercel rewrites in production)
NEXT_PUBLIC_BACKEND_URL=http://localhost:8080

# Google OAuth2 Client ID for Web Sign-In
NEXT_PUBLIC_GOOGLE_CLIENT_ID=your-google-client-id.apps.googleusercontent.com

# Razorpay Key ID for client-side checkout modal
NEXT_PUBLIC_RAZORPAY_KEY_ID=rzp_live_xxxxxxxxxxxx
```

---

## 🛠️ Getting Started & Local Development

### 1. Install Dependencies
```bash
npm install
```

### 2. Run the Development Server
```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### 3. Build for Production
```bash
npm run build
npm run start
```

---

## 🚀 Vercel Deployment & Proxy Setup

The frontend is deployed to Vercel with seamless backend proxying configured in `vercel.json`:

```json
{
  "rewrites": [
    {
      "source": "/api/:path*",
      "destination": "https://<your-render-backend-url>/:path*"
    },
    {
      "source": "/ws/:path*",
      "destination": "https://<your-render-backend-url>/ws/:path*"
    }
  ]
}
```

This ensures zero CORS friction and eliminates mixed-content security warnings when communicating between the HTTPS client and cloud backend.

---

## 🛡️ Security & Privacy

- **No Stored Audio/Video**: WebRTC connections are direct peer-to-peer (P2P). No voice or video data is recorded or stored on any server.
- **Client Anonymity**: User identities are protected with generated public identifiers.
- **Token Protection**: JWTs are managed with authenticated headers and validated on every API boundary via `AuthGuard`.

---

## 👥 Authors & Contributors

- **Pranavi & Lokeshwar M** — UI/UX Design, Frontend Architecture & Implementation
- GitHub: [@Pranavi66421](https://github.com/Pranavi66421) & [@lokeshwarM](https://github.com/lokeshwarM)

---

## 📜 License

This project is proprietary and confidential. Developed for the EXPRESS Mental Wellness Platform.
