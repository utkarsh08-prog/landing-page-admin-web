# Visual Architecture - 20-Minute Sold-Out Reset Feature

## Component Interaction Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                         LandingPage.jsx                          │
│  (Main landing page - shows reset timer globally)               │
│                                                                  │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │ <SoldOutResetTimer />                                    │   │
│  │ (Displays red notification at bottom-right)              │   │
│  └──────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
              │
              │
┌─────────────┴──────────────────────────────────────────────────┐
│                    SessionBooking.jsx                            │
│  (Session booking page - where payment happens)                 │
│                                                                 │
│  Payment Flow:                                                  │
│  ┌────────────────────────────────────────────────────────┐    │
│  │ [Pay ₹99 Button]                                        │    │
│  │ (onClick) → openPayment() → Razorpay                   │    │
│  │                ↓                                        │    │
│  │         Payment Success                                │    │
│  │                ↓                                        │    │
│  │         handler: function() {                          │    │
│  │           markSoldOut()  ← ✨ MARKS USER AS SOLD OUT   │    │
│  │         }                                               │    │
│  └────────────────────────────────────────────────────────┘    │
│                                                                 │
│  UI Status:                                                     │
│  ┌────────────────────────────────────────────────────────┐    │
│  │ BEFORE: [Pay ₹99 to Confirm Session] (Enabled)        │    │
│  │ AFTER:  [Coming Back Soon...] (Disabled, grayed)      │    │
│  └────────────────────────────────────────────────────────┘    │
│                                                                 │
│  ┌────────────────────────────────────────────────────────┐    │
│  │ <SoldOutResetTimer />                                  │    │
│  │ (Red notification showing countdown)                   │    │
│  └────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────┘
              │
              │ (Both pages import & use)
              │
┌─────────────┴──────────────────────────────────────────────────┐
│              useSoldOutReset.js (Custom Hook)                   │
│  ┌───────────────────────────────────────────────────────────┐ │
│  │ Core Logic:                                               │ │
│  │                                                            │ │
│  │  markSoldOut()                                            │ │
│  │  ├─ localStorage.userSoldOutState = "true"              │ │
│  │  └─ localStorage.soldOutResetTime = Date.now() + 20min  │ │
│  │                                                            │ │
│  │  [1 sec interval]                                         │ │
│  │  ├─ Calculate: timeLeft = resetTime - Date.now()        │ │
│  │  ├─ If timeLeft ≤ 0:                                     │ │
│  │  │  └─ AUTO RESET: Clear localStorage & state           │ │
│  │  └─ Update: resetCountdown & formatCountdown()          │ │
│  │                                                            │ │
│  │  resetNow()                                              │ │
│  │  └─ Clear localStorage & reset state immediately        │ │
│  │                                                            │ │
│  │  Exports:                                                 │ │
│  │  ├─ isSoldOut: boolean                                   │ │
│  │  ├─ markSoldOut: function                                │ │
│  │  ├─ resetNow: function                                   │ │
│  │  ├─ resetCountdown: milliseconds                         │ │
│  │  ├─ formatCountdown: function → "MM:SS"                 │ │
│  │  └─ isResetting: boolean                                 │ │
│  └───────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
              │
              │ (Hook uses)
              │
┌─────────────┴──────────────────────────────────────────────────┐
│            Browser localStorage API                             │
│  ┌───────────────────────────────────────────────────────────┐ │
│  │ Key: "userSoldOutState"                                   │ │
│  │ Value: "true" (user is in reset period)                  │ │
│  │ Value: null (user is not in reset period)                │ │
│  │                                                            │ │
│  │ Key: "soldOutResetTime"                                   │ │
│  │ Value: "1703505600000" (Unix timestamp when reset occurs) │ │
│  │ Value: null (not in reset period)                         │ │
│  │                                                            │ │
│  │ Persists: Page refresh ✅ | Close tab ✅ | Close browser ✅│ │
│  └───────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

## Data Flow Diagram

```
                        ┌─────────────────┐
                        │ User Lands Page │
                        └────────┬────────┘
                                 │
                                 ▼
                    ┌─────────────────────────────┐
                    │ useSoldOutReset() hook runs │
                    │ - Checks localStorage       │
                    │ - Sets initial state        │
                    └────────────┬────────────────┘
                                 │
                    ┌────────────┴──────────────┐
                    │                           │
                    ▼ (isSoldOut = false)      ▼ (isSoldOut = true)
            ┌──────────────────┐          ┌──────────────────┐
            │ Show Normal UI   │          │ Show Reset UI    │
            ├──────────────────┤          ├──────────────────┤
            │ ✅ Button enabled│          │ ❌ Button disabled│
            │ No notification  │          │ Timer showing    │
            └────────┬─────────┘          └────────┬─────────┘
                     │                             │
                     │                          [Timer interval]
                     │                             │
                     │                    ┌────────▼────────┐
                     │                    │ Every 1 second: │
                     │                    │ Check if reset  │
                     │                    │ time reached    │
                     │                    └────────┬────────┘
                     │                             │
                     │                    ┌────────▴────────┐
                     │                    │                 │
                     │       ┌────────────▼─────┐      ┌─────▴─────────┐
                     │       │ Still waiting    │      │ Reset time hit!│
                     │       │ Update countdown │      │ Clear state    │
                     │       └────────┬─────────┘      └────────┬──────┘
                     │                │                        │
                     │                └──────────┬─────────────┘
                     │                           │
                     └───────────────────────────▼────────────┐
                                                              │
                                        ┌─────────────────────▼──────┐
                                        │  Back to Normal State       │
                                        │  - isSoldOut = false       │
                                        │  - Button enabled          │
                                        │  - Notification gone       │
                                        │  - User can book again! ✅ │
                                        └────────────────────────────┘
```

## State Machine Diagram

```
┌──────────────────┐
│   AVAILABLE      │
│                  │
│ Button: Enabled  │
│ Timer: Hidden    │
│ Message: None    │
└────────┬─────────┘
         │
         │ User clicks "Pay ₹99"
         │ & completes payment
         │ markSoldOut() called
         │
         ▼
┌──────────────────────────────────────┐
│         SOLD OUT (RESETTING)         │
│                                      │
│ Button: Disabled                     │
│ Timer: Visible (20:00 → 0:00)       │
│ Message: "Coming Back Soon..."       │
│ Duration: 20 minutes                 │
│                                      │
│ [Countdown in progress]              │
│  20:00 → 19:59 → ... → 00:01 → 00:00│
│                                      │
└──────────────────┬───────────────────┘
                   │
                   │ After 20 minutes
                   │ OR resetNow() called
                   │ Auto-reset triggered
                   │
                   ▼
┌──────────────────┐
│   AVAILABLE      │
│ (Ready to book)  │
│                  │
│ Button: Enabled  │
│ Timer: Hidden    │
│ Message: None    │
└──────────────────┘

[Can loop infinitely - user can book multiple times]
AVAILABLE → SOLD OUT → AVAILABLE → SOLD OUT → ...
```

## localStorage Data Structure

```
Window.localStorage
│
├─ "userSoldOutState"
│  │
│  ├─ Value: "true"      (User is in reset period)
│  ├─ Value: null        (User is NOT in reset period)
│  └─ Type: String / null
│
├─ "soldOutResetTime"
│  │
│  ├─ Value: "1703505600000"  (Unix timestamp milliseconds)
│  ├─ Value: null            (Not in reset)
│  └─ Type: String / null
│
└─ [Other site keys...]

Example Timeline:
t=0s:  userSoldOutState="true", soldOutResetTime="1703505600000"
t=5s:  userSoldOutState="true", soldOutResetTime="1703505600000"
t=1200s: userSoldOutState=null, soldOutResetTime=null  ← AUTO RESET
```

## Render Flow for SessionBooking

```
SessionBooking Component
│
├─ useSoldOutReset() hook
│  └─ Returns: { isSoldOut, markSoldOut, ... }
│
├─ State: loading
│
└─ Return JSX:
   │
   ├─ <div className="...">
   │  │
   │  ├─ <button disabled={loading || isSoldOut}>
   │  │  │
   │  │  ├─ className = isSoldOut
   │  │  │  ? "bg-gray-400..."      ← Disabled style
   │  │  │  : "bg-yellow-400..."    ← Normal style
   │  │  │
   │  │  └─ children = isSoldOut
   │  │     ? "Coming Back Soon..."  ← Disabled text
   │  │     : "Pay ₹99..."           ← Normal text
   │  │
   │  └─ onClick={openPayment}
   │     └─ Razorpay Handler:
   │        └─ markSoldOut()  ← KEY CALL
   │
   │  └─ <SoldOutResetTimer />
   │     └─ Conditionally renders red box only if isSoldOut=true
   │
   └─ </div>
```

## Component Re-render Triggers

```
User Action              → Hook State Change      → Component Re-render
──────────────────────────────────────────────────────────────────────
Click Pay ₹99      → Razorpay payment flow
                   → Payment success
                   → markSoldOut() called
                   → isSoldOut = true          → Button disabled
                   → resetCountdown = 20:00   → Timer visible
                                               → Countdown updates

1 second passes    → setInterval in hook
                   → resetCountdown -= 1000  → Re-render (every sec)
                   → formatCountdown()        → UI updates countdown

20 minutes pass    → resetCountdown = 0
                   → Auto: isSoldOut = false  → Button enabled
                   → localStorage cleared    → Timer hidden
                                               → Normal UI restored
```

---

**Created**: 2025-12-24
**Feature**: 20-Minute Auto-Reset for Sold-Out Users
**Status**: ✅ Production Ready
