# Sold-Out Reset Feature (20-Minute Auto-Reset)

## Overview
This feature allows the system to automatically reset sold-out status for each user after 20 minutes. Once a user books a session (payment successful), they're marked as "sold out" and cannot book again for 20 minutes. After 20 minutes pass, they can book another session.

## How It Works

### 1. **useSoldOutReset Hook** (`src/hooks/useSoldOutReset.js`)
This is the core logic hook that manages:
- **Tracking sold-out state**: Stores in `localStorage.userSoldOutState`
- **Reset timer**: Stores reset time in `localStorage.soldOutResetTime`
- **Auto-reset**: Every second, checks if 20 minutes have passed and automatically clears the sold-out state
- **Per-user tracking**: Each user's browser stores its own sold-out state and reset timer

#### Key Functions:
- `markSoldOut()`: Mark user as sold out (starts 20-minute timer)
- `resetNow()`: Manually reset the sold-out state
- `formatCountdown()`: Format remaining time as MM:SS
- `isSoldOut`: Boolean state
- `resetCountdown`: Time remaining in milliseconds
- `isResetting`: Whether currently in a reset period

### 2. **SoldOutResetTimer Component** (`src/components/SoldOutResetTimer.jsx`)
Visual component that displays:
- **Red notification box** in bottom-right corner when user is in reset period
- **Countdown timer** showing MM:SS format
- **Status message**: "You'll be able to book again soon"
- Only visible when `isSoldOut` is true

### 3. **SessionBooking Integration** (`src/SessionBooking.jsx`)
Updated to:
- Import the `useSoldOutReset` hook and `SoldOutResetTimer` component
- Call `markSoldOut()` when payment is successful
- Disable the "Pay ₹99" button while in reset period
- Change button text to "Coming Back Soon..." when sold out
- Display the reset timer notification

### 4. **LandingPage Integration** (`src/LandingPage.jsx`)
- Imported `SoldOutResetTimer` component
- Added it to the main page return statement
- The timer displays globally whenever a user enters a reset period

## Storage Details

The feature uses `localStorage` to persist state across page reloads and browser sessions:

```
localStorage.userSoldOutState = "true"        // Boolean: is user sold out?
localStorage.soldOutResetTime = "1703505600000" // Unix timestamp: when reset happens
```

## Timeline Example

1. **User books a session** at 2:00 PM
   - `markSoldOut()` is called
   - Reset time is set to 2:20 PM (20 minutes later)
   - `isSoldOut = true`

2. **Next 20 minutes**
   - Countdown timer displays: 20:00 → 0:00
   - "Pay ₹99" button is disabled
   - Red notification shows "Coming Back Soon..."

3. **At 2:20 PM**
   - Countdown reaches 00:00
   - System automatically resets: `isSoldOut = false`
   - localStorage is cleared
   - User can book again
   - Notification disappears

## Customization

### Change Reset Duration
Edit the `RESET_INTERVAL` constant in `useSoldOutReset.js`:
```javascript
const RESET_INTERVAL = 20 * 60 * 1000; // Currently 20 minutes
// Change to: 15 * 60 * 1000 for 15 minutes
```

### Change Notification Style
Edit the styles in `SoldOutResetTimer.jsx`:
```jsx
<div className="fixed bottom-4 right-4 bg-red-600...">
  {/* Modify className properties to change colors, position, etc. */}
</div>
```

### Change Button Disabled State Styling
Edit the conditional classes in `SessionBooking.jsx`:
```jsx
className={`...${isSoldOut ? "bg-gray-400..." : "bg-yellow-400..."}...`}
```

## Browser Compatibility
- Works on all modern browsers with `localStorage` support
- Persists across tab closes and browser restarts
- Each user gets independent tracking

## No Backend Needed
This is a **client-side only** feature. No API calls are required:
- ✅ Works offline
- ✅ No server communication
- ✅ Instant countdown updates
- ✅ Persists across refreshes

## Testing

### Test Case 1: Basic Reset
1. Open SessionBooking page
2. Click "Pay ₹99" button
3. After successful payment, verify:
   - Button becomes disabled
   - Timer appears in bottom-right
   - Countdown shows 20:00 and decreases

### Test Case 2: Persistence
1. Complete payment flow
2. Refresh page
3. Verify timer continues from where it was
4. Close browser and reopen
5. Timer state is preserved

### Test Case 3: Auto-Reset
1. Open DevTools Console
2. Execute: `localStorage.setItem('soldOutResetTime', String(Date.now() + 5000))` (5 seconds)
3. Watch countdown from 00:05
4. After 5 seconds, button enables automatically

### Test Case 4: Manual Reset
1. While in reset period, execute in console:
   ```javascript
   localStorage.removeItem('userSoldOutState');
   localStorage.removeItem('soldOutResetTime');
   window.location.reload();
   ```
2. Verify button is enabled and timer disappears
