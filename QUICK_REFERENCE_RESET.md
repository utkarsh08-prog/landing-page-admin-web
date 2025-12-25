# ⚡ Quick Reference - 20-Minute Sold-Out Reset

## Files Created/Modified

### ✨ NEW FILES
| File | Purpose |
|------|---------|
| `src/hooks/useSoldOutReset.js` | Core logic - 20-min reset timer per user |
| `src/components/SoldOutResetTimer.jsx` | Visual notification box with countdown |

### 🔧 MODIFIED FILES
| File | Changes |
|------|---------|
| `src/SessionBooking.jsx` | Added reset on payment, disable button, show timer |
| `src/LandingPage.jsx` | Import and display timer component globally |

## How to Use in Your Code

### In Any Component - Get Reset Status:
```javascript
import useSoldOutReset from '../hooks/useSoldOutReset';

function MyComponent() {
  const { isSoldOut, markSoldOut, resetNow, formatCountdown } = useSoldOutReset();
  
  if (isSoldOut) {
    return <div>User is sold out. Reset in: {formatCountdown()}</div>;
  }
  
  return <button onClick={() => markSoldOut()}>Mark as Sold Out</button>;
}
```

## API Reference

### `useSoldOutReset()` Hook

#### Return Object:
```javascript
{
  isSoldOut: boolean,           // Is user currently in reset period?
  markSoldOut: function,        // Call this to start 20-min reset
  resetNow: function,           // Call this to immediately reset
  resetCountdown: number,       // Milliseconds remaining (0 if not resetting)
  formatCountdown: function,    // Returns "MM:SS" format string
  isResetting: boolean          // True if resetCountdown > 0
}
```

#### Example Usage:
```javascript
const { isSoldOut, markSoldOut, formatCountdown } = useSoldOutReset();

// After payment successful:
markSoldOut();  // Starts 20-minute timer

// Display countdown:
console.log(formatCountdown());  // "20:00"

// Check status:
if (isSoldOut) {
  console.log('User must wait before booking again');
}

// Force reset (manual override):
resetNow();
```

## Console Commands for Testing

### Start 20-Min Timer Now:
```javascript
localStorage.setItem('userSoldOutState', 'true');
localStorage.setItem('soldOutResetTime', String(Date.now() + 20*60*1000));
window.location.reload();
```

### Start 5-Sec Timer (Quick Test):
```javascript
localStorage.setItem('userSoldOutState', 'true');
localStorage.setItem('soldOutResetTime', String(Date.now() + 5000));
window.location.reload();
```

### Clear Reset (Manual Reset):
```javascript
localStorage.removeItem('userSoldOutState');
localStorage.removeItem('soldOutResetTime');
window.location.reload();
```

### Check Current Status:
```javascript
console.log('Sold Out:', localStorage.getItem('userSoldOutState'));
console.log('Reset Time:', localStorage.getItem('soldOutResetTime'));
```

## Customization Cheatsheet

### Change 20 Minutes to 15 Minutes:
**File**: `src/hooks/useSoldOutReset.js`
```javascript
// Line ~10
const RESET_INTERVAL = 15 * 60 * 1000;  // Changed from 20 to 15
```

### Change Timer Position (Top-Left Instead of Bottom-Right):
**File**: `src/components/SoldOutResetTimer.jsx`
```jsx
// Line ~18
<div className="fixed top-4 left-4 ...">  // Changed from bottom-4 right-4
```

### Change Timer Color (Green Instead of Red):
**File**: `src/components/SoldOutResetTimer.jsx`
```jsx
// Line ~18
<div className="...bg-green-600...">  // Changed from bg-red-600
```

### Change Disabled Button Style:
**File**: `src/SessionBooking.jsx`
```jsx
// Line ~99-103
isSoldOut 
  ? "bg-blue-400 text-white"  // Change these colors
  : "bg-yellow-400 hover:bg-yellow-300 text-black"
```

## Behavior Timeline

```
t=0:00   User pays → markSoldOut() called
├─ isSoldOut = true ✅
├─ Timer starts: 20:00
├─ Button disabled
└─ Notification shows

t=10:00  (10 minutes pass)
├─ formatCountdown() = "10:00"
├─ Button still disabled
└─ User waits...

t=19:59  (Just before reset)
├─ formatCountdown() = "00:01"
├─ Button still disabled
└─ 1 second left...

t=20:00  (RESET!)
├─ isSoldOut = false ✅
├─ Timer stops
├─ Notification disappears
├─ Button enabled
└─ User can book again! 🎉
```

## Debugging Tips

### Timer Not Working?
1. Check browser localStorage is enabled
2. Open DevTools > Application > Storage > localStorage
3. Look for keys: `userSoldOutState`, `soldOutResetTime`
4. If missing, timer wasn't started

### Button Not Disabling?
1. Check `isSoldOut` state in component
2. Verify `markSoldOut()` was called
3. Check console for errors
4. Refresh page to reload state

### Timer Not Showing?
1. Check if `SoldOutResetTimer` is imported in SessionBooking
2. Check if component is in JSX return
3. Open DevTools and search for the notification div
4. Check Console for any errors

### Time Not Updating?
1. Check browser console for errors
2. Verify `formatCountdown()` function exists
3. Look for `setInterval` in useEffect
4. Try manual reset and reload

## Support

### What if you want to change the duration later?
Just edit `RESET_INTERVAL` in `useSoldOutReset.js` - it's a single line!

### What if you need user-specific durations?
Modify the hook to accept a parameter:
```javascript
export default function useSoldOutReset(durationMinutes = 20) {
  const RESET_INTERVAL = durationMinutes * 60 * 1000;
  // ... rest of code
}
```

### What if localStorage is disabled?
The hook has try-catch blocks, so it won't crash - it will just use in-memory state (lost on refresh).

---

**Status**: ✅ Production Ready
**Testing**: Manual console testing or wait for natural payment flow
**Impact**: No breaking changes, fully backward compatible
