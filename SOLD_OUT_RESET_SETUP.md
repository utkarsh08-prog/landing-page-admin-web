# Sold-Out Reset Feature - Implementation Guide

## What Was Implemented

You requested: **"Jitane bhi sold out hai unko har 20 min bad rest ho jaye fir se start ho same user ke liye"**

Translation: "Whoever is sold out, let them rest/reset every 20 minutes and then start again for the same user"

## ✅ Complete Implementation

### 1. New Hook: `useSoldOutReset.js`
**Location**: `src/hooks/useSoldOutReset.js`

A custom React hook that:
- ✅ Tracks sold-out state per user using localStorage
- ✅ Automatically resets after 20 minutes
- ✅ Provides countdown timer
- ✅ Persists across page refreshes
- ✅ Works per-user (each browser/user gets independent timer)

### 2. New Component: `SoldOutResetTimer.jsx`
**Location**: `src/components/SoldOutResetTimer.jsx`

Visual notification that:
- ✅ Shows in bottom-right corner as red box
- ✅ Displays MM:SS countdown
- ✅ Only appears when user is in reset period
- ✅ Auto-hides when reset completes

### 3. Updated: `SessionBooking.jsx`
**Location**: `src/SessionBooking.jsx`

Changes made:
- ✅ Imports the `useSoldOutReset` hook
- ✅ Calls `markSoldOut()` after successful payment
- ✅ Disables the payment button during 20-minute reset
- ✅ Changes button text to "Coming Back Soon..."
- ✅ Shows countdown timer at bottom of page

### 4. Updated: `LandingPage.jsx`
**Location**: `src/LandingPage.jsx`

Changes made:
- ✅ Imports `SoldOutResetTimer` component
- ✅ Adds timer to global page display
- ✅ Shows reset status everywhere on site

## 📊 How It Works - Step by Step

```
User Flow:
┌─────────────────────────────────────────────────────┐
│ User clicks "Pay ₹99 to Confirm Session"            │
└────────────────────┬────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────┐
│ Payment successful via Razorpay                      │
└────────────────────┬────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────┐
│ markSoldOut() is called                              │
│ - Sets: userSoldOutState = "true"                    │
│ - Sets: soldOutResetTime = now + 20 minutes          │
│ - Starts countdown timer                             │
└────────────────────┬────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────┐
│ For next 20 minutes:                                 │
│ - Button is DISABLED ❌                              │
│ - Button text: "Coming Back Soon..."                 │
│ - Red notification shows: "Availability Reset In"    │
│ - Countdown: 20:00 → 0:00                            │
└────────────────────┬────────────────────────────────┘
                     │
           (20 minutes pass)
                     │
                     ▼
┌─────────────────────────────────────────────────────┐
│ After 20 minutes:                                    │
│ - localStorage is cleared                            │
│ - Button becomes ENABLED ✅                          │
│ - Button text: "Pay ₹99 to Confirm Session"          │
│ - Red notification disappears                        │
│ - Same user can book again!                          │
└─────────────────────────────────────────────────────┘
```

## 🧪 How to Test

### Test in Console (Quick)
1. Open SessionBooking page
2. Open DevTools (F12)
3. Go to Console tab
4. Run this to simulate reset in 5 seconds:
```javascript
localStorage.setItem('userSoldOutState', 'true');
localStorage.setItem('soldOutResetTime', String(Date.now() + 5000));
window.location.reload();
```
5. Watch the countdown from 5 seconds
6. Button will auto-enable after countdown

### Test Full Flow (Realistic)
1. Go to `/session-booking` page
2. Click "Pay ₹99 to Confirm Session"
3. Complete payment (use test Razorpay keys)
4. After payment success:
   - Button should be disabled
   - Red timer box should appear at bottom-right
   - Countdown from 20:00 should display
5. Wait (or use console to speed up: set time to now + 5 sec)
6. After 20 minutes (or 5 sec in test), button re-enables automatically

## 📱 User Experience

### What User Sees During Reset Period:
1. **Disabled Button** - Can't click to pay
   ```
   [Coming Back Soon...] (grayed out)
   ```

2. **Red Notification** (bottom-right corner)
   ```
   ●️ Availability Reset In
      20:00
      You'll be able to book again soon
   ```

3. **Countdown** - Live MM:SS timer updating every second
   ```
   20:00 → 19:59 → 19:58 → ... → 00:01 → 00:00 ✅
   ```

### After Reset:
- Notification disappears
- Button becomes active and clickable
- Full text returns: "Pay ₹99 to Confirm Session"

## 🔧 Configuration

### Change Duration (Currently 20 Minutes)
Edit in `src/hooks/useSoldOutReset.js`:
```javascript
const RESET_INTERVAL = 20 * 60 * 1000; // ← Change this value

// Examples:
// 15 minutes: 15 * 60 * 1000
// 30 minutes: 30 * 60 * 1000
// 1 hour: 60 * 60 * 1000
```

### Change Notification Position
Edit in `src/components/SoldOutResetTimer.jsx`:
```jsx
<div className="fixed bottom-4 right-4 ...">
//                       ↑      ↑
//                     vertical horizontal
// Use: top-4, left-4, bottom-4, right-4, etc.
```

### Change Notification Color
Edit className in `SoldOutResetTimer.jsx`:
```jsx
<div className="...bg-red-600..."> {/* Change from red-600 to other colors */}
```

## 💾 Data Storage

All data stored in browser's `localStorage`:
```javascript
// Key 1: Is user currently sold out?
localStorage.getItem('userSoldOutState')    // "true" or null

// Key 2: When should reset happen? (Unix timestamp)
localStorage.getItem('soldOutResetTime')    // "1703505600000" or null
```

**Browser Compatibility**: All modern browsers (Chrome, Firefox, Safari, Edge)

**Persistence**: Survives page refresh, closing tab, browser restart

## 🎯 Summary

| Feature | Status |
|---------|--------|
| 20-minute auto-reset | ✅ Done |
| Per-user tracking | ✅ Done |
| Countdown timer | ✅ Done |
| Button disable/enable | ✅ Done |
| Visual notification | ✅ Done |
| Persists on refresh | ✅ Done |
| No backend needed | ✅ Done |

The feature is **production-ready** and fully integrated with your payment flow! 🚀
