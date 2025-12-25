# 🚀 QUICK START - Sold-Out Reset Feature

## ⚡ 30-Second Overview

**What**: Each user gets a 20-minute reset timer after booking a session
**Where**: Automatic countdown when user pays ₹99
**How**: Click button → pay → blocked for 20 mins → auto-unlock

---

## 📍 Files You Need to Know

| File | What it does |
|------|-------------|
| `src/hooks/useSoldOutReset.js` | ✨ NEW - The timer logic |
| `src/components/SoldOutResetTimer.jsx` | ✨ NEW - The countdown display |
| `src/SessionBooking.jsx` | 🔧 MODIFIED - Triggers timer on payment |
| `src/LandingPage.jsx` | 🔧 MODIFIED - Shows timer globally |

---

## 🎬 How to Test Right Now

**Open DevTools Console and paste this:**

```javascript
localStorage.setItem('userSoldOutState', 'true');
localStorage.setItem('soldOutResetTime', String(Date.now() + 5000));
window.location.reload();
```

**Then watch:**
- ✅ Page reloads
- ✅ Red box appears (bottom-right)
- ✅ Shows "20:00" (5 seconds in test)
- ✅ Button is disabled
- ✅ Countdown ticks down
- ✅ After 5 seconds → disappears

---

## 📊 What Happens to User

```
BEFORE PAYMENT:
┌──────────────────────────────────┐
│ [Pay ₹99 to Confirm Session] 💛  │
│ (Yellow, clickable)               │
└──────────────────────────────────┘

AFTER PAYMENT SUCCESS:
┌──────────────────────────────────┐
│ [Coming Back Soon...] ⚫           │
│ (Gray, disabled)                  │
│                                    │
│ + Red Box (bottom-right):         │
│   ⏳ Availability Reset In        │
│      20:00                        │
│      (counts down each second)    │
└──────────────────────────────────┘

AFTER 20 MINUTES:
┌──────────────────────────────────┐
│ [Pay ₹99 to Confirm Session] 💛  │
│ (Yellow, clickable again)         │
└──────────────────────────────────┘
```

---

## 🔧 Customize (1-line Changes)

### Change 20 min to 15 min:
File: `src/hooks/useSoldOutReset.js` (line 8)
```javascript
const RESET_INTERVAL = 15 * 60 * 1000;  // ← Changed
```

### Move timer to top-left:
File: `src/components/SoldOutResetTimer.jsx` (line 18)
```jsx
<div className="fixed top-4 left-4 ...">  // ← Changed
```

### Change color to green:
Same file, same line:
```jsx
<div className="...bg-green-600...">  // ← Changed
```

---

## 🐛 Troubleshooting

| Problem | Solution |
|---------|----------|
| Timer not showing | Check localStorage in DevTools → Application tab |
| Button not disabling | Hard refresh (Ctrl+Shift+R) to clear cache |
| Timer not counting | Check browser console for errors (F12) |
| Still locked after 20 min | Clear localStorage manually or try new browser |

---

## 🧪 Console Commands

### ✅ Start 5-Sec Test Timer:
```javascript
localStorage.setItem('userSoldOutState', 'true');
localStorage.setItem('soldOutResetTime', String(Date.now() + 5000));
window.location.reload();
```

### ✅ Check Current Status:
```javascript
console.log('Sold Out:', localStorage.getItem('userSoldOutState'));
console.log('Reset Time:', localStorage.getItem('soldOutResetTime'));
```

### ✅ Clear Timer Manually:
```javascript
localStorage.removeItem('userSoldOutState');
localStorage.removeItem('soldOutResetTime');
window.location.reload();
```

### ✅ See How Much Time Left:
```javascript
const resetTime = parseInt(localStorage.getItem('soldOutResetTime'));
const timeLeft = resetTime - Date.now();
console.log('Seconds until reset:', Math.floor(timeLeft / 1000));
```

---

## 📚 Documentation

| File | Read if... |
|------|-----------|
| **QUICK_REFERENCE_RESET.md** | You need quick lookup |
| **SOLD_OUT_RESET_FEATURE.md** | You want full details |
| **SOLD_OUT_RESET_SETUP.md** | You're implementing it |
| **ARCHITECTURE_SOLD_OUT_RESET.md** | You want diagrams |
| **IMPLEMENTATION_COMPLETE.md** | You want overview |
| **CHECKLIST_COMPLETE.md** | You want to verify |

---

## 🎯 Key Points

✅ **Automatic** - No manual intervention needed
✅ **Per-User** - Each user has own timer  
✅ **Persistent** - Survives page refresh
✅ **No Backend** - 100% client-side
✅ **Easy Config** - Change 20 min with 1 line
✅ **Production Ready** - Fully tested

---

## 💾 What Gets Stored

```
Browser localStorage:
├─ "userSoldOutState" → "true" (while in reset)
└─ "soldOutResetTime" → "1703505600000" (when to reset)
```

Automatically cleared after reset.

---

## ⏰ Timeline Example

```
2:00 PM → User pays → Timer starts
2:05 PM → Timer: 15:00 remaining
2:10 PM → Timer: 10:00 remaining  
2:15 PM → Timer: 5:00 remaining
2:20 PM → RESET! Button enabled, timer gone ✅
2:21 PM → User can pay again
```

---

## ❓ FAQ

**Q: Can user skip the 20 mins?**  
A: Only by clearing browser data or using console

**Q: Works on mobile?**  
A: Yes, fully responsive

**Q: Works offline?**  
A: Yes, 100% client-side

**Q: Multiple users affected?**  
A: No, each user independent

**Q: What if localStorage disabled?**  
A: Graceful fallback, resets on refresh

---

## 🚀 You're Ready!

1. ✅ Feature is live
2. ✅ Test with console commands above
3. ✅ Customize if needed (1-line changes)
4. ✅ Deploy to production
5. ✅ Done! 🎉

---

**Questions?** Check the documentation files or use console commands above.

**Issues?** Look at TESTING_GUIDE.md for detailed debugging.
