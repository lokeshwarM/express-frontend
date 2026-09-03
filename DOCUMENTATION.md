# 📖 EXPRESS Frontend — Complete Technical & Architectural Specification

This document provides a comprehensive technical breakdown of the **EXPRESS Frontend** application built with Next.js 16 (App Router), React 19, TypeScript, and Tailwind CSS v4.

---

## 📑 Table of Contents

1. [Architectural Principles & Layout](#1-architectural-principles--layout)
2. [Routing Architecture & Page Map](#2-routing-architecture--page-map)
3. [Global State & Context Providers](#3-global-state--context-providers)
4. [WebRTC Audio/Video Connection Engine](#4-webrtc-audiovideo-connection-engine)
5. [Real-Time STOMP Messaging & Incoming Call Handshake](#5-real-time-stomp-messaging--incoming-call-handshake)
6. [Payment Gateway Integration (Razorpay)](#6-payment-gateway-integration-razorpay)
7. [Authentication, Route Protection & Guards](#7-authentication-route-protection--guards)
8. [Design System & UI Components](#8-design-system--ui-components)

---

## 1. Architectural Principles & Layout

The frontend architecture prioritizes:
- **Zero Latency Interaction**: Real-time STOMP WebSocket communication for instantaneous call dispatches.
- **Privacy First**: Complete isolation of personal identity with anonymous pseudonyms.
- **Resilient Media Streaming**: Graceful WebRTC ICE restart and fallback handling for varying network conditions.
- **Unified Clean Layout**: Global providers wrapping client components in `src/app/layout.tsx`.

```
src/app/layout.tsx
  └── ListenerSocketProvider
        └── CallProvider
              └── Header / Navbar
                    └── Page Component ({children})
                          └── Floating Modals (IncomingCallPopup, ReviewModal)
```

---

## 2. Routing Architecture & Page Map

The application follows the Next.js 16 App Router hierarchy:

```
src/app/
├── (Marketing)
│   └── page.tsx                   # Public Landing Page & Pitch
├── (Auth Flow)
│   ├── login/page.tsx             # Credential & Google Sign-In
│   ├── signup/page.tsx            # 2-Step OTP Registration
│   ├── verify-otp/page.tsx        # OTP Account Activation
│   ├── forgot-password/page.tsx   # Request Password Reset OTP
│   └── reset-password/page.tsx    # Reset Password with OTP
├── (User Space - Protected)
│   ├── dashboard/page.tsx         # User Central Hub (Match & Call)
│   ├── user-tags/page.tsx         # Mood & Topic Tag Preference
│   ├── user-profile/page.tsx      # Profile Details & Password Update
│   ├── recharge/page.tsx          # Razorpay Wallet Top-Up
│   └── history/page.tsx           # User Historical Call Records
├── (Call Room - Protected)
│   └── call/page.tsx              # WebRTC Active Call Screen
├── (Listener Space - Protected)
│   ├── listener-dashboard/page.tsx# Online Switch, Live Stats, Quick Actions
│   ├── listener-tags/page.tsx     # Listener Expertise Areas
│   ├── listener-reviews/page.tsx  # Caller Reviews & Feedback
│   ├── listener-history/page.tsx  # Completed Session Logs
│   ├── listener-withdraw/page.tsx # UPI / Bank Payout Requests
│   └── listener-profile/page.tsx  # Listener Profile & Security
└── (Administration - Protected)
    └── admin/page.tsx             # Platform Metrics, Moderation, Ledger
```

---

## 3. Global State & Context Providers

### 1. `ListenerSocketContext.tsx`
Manages the persistent WebSocket connection for listeners:
- **Connection**: Connects via SockJS client to `/ws` when `role === "LISTENER"`.
- **Subscription**: Subscribes to `/topic/listener/{listenerId}`.
- **Alert Dispatch**: Triggers audio ringtone and populates `incomingCall` state when an incoming session request arrives.
- **Reconnection Logic**: Automatic exponential backoff reconnection if the socket drops.

### 2. `CallContext.tsx`
Coordinates active session orchestration:
- **Tracks Session ID, Remote Listener/User Display Name, Call Type (`VOICE` vs `VIDEO`)**.
- **Media Controls**: State management for `isMuted`, `isVideoEnabled`, `isSpeakerOn`.
- **Fair Billing Clock**: Synchronizes the real-time call timer once the peer connection state turns `connected`.

---

## 4. WebRTC Audio/Video Connection Engine

```mermaid
sequenceDiagram
    autonumber
    participant Caller as Caller Browser (User)
    participant STOMP as STOMP Broker (/ws)
    participant Callee as Callee Browser (Listener)

    Caller->>Caller: getUserMedia({ audio: true, video: isVideo })
    Caller->>Caller: createOffer() -> setLocalDescription()
    Caller->>STOMP: send("/app/signal", { type: "offer", sdp })
    STOMP->>Callee: broadcast to /topic/signal

    Callee->>Callee: getUserMedia({ audio: true, video: isVideo })
    Callee->>Callee: setRemoteDescription(offer)
    Callee->>Callee: createAnswer() -> setLocalDescription()
    Callee->>STOMP: send("/app/signal", { type: "answer", sdp })
    STOMP->>Caller: broadcast to /topic/signal

    Caller->>Caller: setRemoteDescription(answer)

    par ICE Candidate Exchange
        Caller->>STOMP: send candidate
        STOMP->>Callee: receive candidate -> addIceCandidate()
        Callee->>STOMP: send candidate
        STOMP->>Caller: receive candidate -> addIceCandidate()
    end

    Note over Caller,Callee: WebRTC Connected! Direct P2P Media Stream Active
```

### Key Implementation Details (`src/app/call/page.tsx`)
- **STUN Servers**: Configured with `stun:stun.l.google.com:19302` for NAT traversal.
- **Connection Verification**: Uses `peerConnection.onconnectionstatechange` to notify backend `/api/sessions/{id}/connected` strictly when ICE connection succeeds.
- **Media Track Teardown**: Ensures all hardware microphone and camera tracks are explicitly stopped (`track.stop()`) on session teardown to release device resources.

---

## 5. Real-Time STOMP Messaging & Incoming Call Handshake

```mermaid
graph TD
    A[User clicks 'Start Call'] --> B[Backend matches Listener & creates Session]
    B --> C[Backend pushes alert to /topic/listener/listenerId]
    C --> D[ListenerSocketContext intercepts alert]
    D --> E[Plays Call Ringtone & Displays IncomingCallPopup]
    E -->|Accept| F[Navigate to /call & Start WebRTC Handshake]
    E -->|Decline| G[Call Cancelled & Session cleaned up]
```

---

## 6. Payment Gateway Integration (Razorpay)

Wallet recharges follow Razorpay's Standard Checkout SDK:

1. **Order Creation**: Frontend calls `api.createPaymentOrder(amount)`. Backend requests Razorpay API and returns `orderId`, `currency`, `amount`, and `keyId`.
2. **Checkout Modal**: Loads `https://checkout.razorpay.com/v1/checkout.js` dynamically. Opens Razorpay dialog with pre-filled anonymous email/phone.
3. **Verification**: Upon success callback, payload containing `razorpayOrderId`, `razorpayPaymentId`, and `razorpaySignature` is sent to `/api/payment/verify`.
4. **Instant Balance Sync**: On verified status, the wallet balance updates automatically on UI.

---

## 7. Authentication, Route Protection & Guards

### `AuthGuard.tsx`
Client-side component wrapping protected routes:
- Inspects `localStorage.getItem("token")`.
- Checks user role against route permission requirements:
  - `/dashboard`, `/recharge`, `/history`, `/user-tags` $\rightarrow$ Allowed for `USER`.
  - `/listener-dashboard`, `/listener-*` $\rightarrow$ Allowed for `LISTENER`.
  - `/admin` $\rightarrow$ Allowed for `ADMIN`.
- Unauthenticated or unauthorized visitors are immediately redirected to `/login` or `/dashboard`.

---

## 8. Design System & UI Components

- **Typography**: Optimized clean sans-serif typography with high legibility.
- **Color Palette**: Dark-mode primary aesthetic with rich gradients, indigo/purple primary accents, emerald success indicators, and amber alert badges.
- **Micro-Interactions**: Framer Motion animated cards, ringing ripple animations for incoming calls, glowing active indicators for online listeners, and smooth modal transitions.
