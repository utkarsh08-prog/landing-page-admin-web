# Testing & Verification Guide

## Live Test Steps

Follow these steps to verify the header sync is working:

---

## Test 1: Basic Connectivity ✓

### Step 1.1: Verify Backend is Running
```powershell
# In PowerShell, run:
(curl http://localhost:5000).content

# Expected output:
# API is running...
```

**✓ Passed:** You see "API is running..."  
**✗ Failed:** Check Terminal 1 (backend)

---

### Step 1.2: Verify MongoDB Connected
```powershell
# Check backend logs in Terminal 1
# You should see:
# Server running on port 5000
# MongoDB Connected: 127.0.0.1
```

**✓ Passed:** Both messages show  
**✗ Failed:** Start MongoDB: `mongod`

---

### Step 1.3: Verify Admin Panel Running
```
URL: http://localhost:5173
Expected: Admin dashboard loads
```

**✓ Passed:** Login page or dashboard shows  
**✗ Failed:** Check Terminal 2 (admin panel)

---

## Test 2: Data Fetch ✓

### Step 2.1: Check API Response
```powershell
# Fetch header section
$response = Invoke-WebRequest `
  -Uri "http://localhost:5000/api/sections/header" `
  -UseBasicParsing

$response.Content | ConvertFrom-Json | ConvertTo-Json | Write-Host

# Expected: JSON with key "header" and extraData object
```

**✓ Passed:** JSON response with header data  
**✗ Failed:** Check backend is running on 5000

---

### Step 2.2: Check All Sections
```powershell
# Fetch all sections
$response = Invoke-WebRequest `
  -Uri "http://localhost:5000/api/sections" `
  -UseBasicParsing

($response.Content | ConvertFrom-Json).count

# Expected: Should show array of sections
```

**✓ Passed:** Shows array of sections  
**✗ Failed:** MongoDB may not have data

---

## Test 3: Live Sync Test ✓ (The Main Test)

### Step 3.1: Setup
- **Terminal 1:** Backend running on :5000
- **Terminal 2:** Admin Panel running on :5173
- **Terminal 3:** Main website ready (haven't run yet)

### Step 3.2: Open Admin Panel
```
URL: http://localhost:5173
Action: Navigate to "Upper Section" or "Header" tab
```

### Step 3.3: Make a Test Change
```
Find the field: "Page Heading"
Current value: (whatever is there)
Change to: "🧪 TEST HEADING - Updated"
```

### Step 3.4: Save the Change
```
Click: "Save Header" button
Expected: "✅ Header saved" message appears
```

**Screenshot:**
```
┌─────────────────────────────────────┐
│  Admin Panel                        │
├─────────────────────────────────────┤
│  Page Heading:                      │
│  [🧪 TEST HEADING - Updated     ]  │
│  Page Subheading:                   │
│  [Get clarity, strategy...       ]  │
│                                     │
│  [Save Header]  ← Click here        │
│                                     │
│  ✅ Header saved.                   │ ← Success message
└─────────────────────────────────────┘
```

### Step 3.5: Check Backend Logs
```
Terminal 1 should show:
- PUT /api/sections/header 200
- MongoDB save operation logged
```

### Step 3.6: Start Main Website
```powershell
# In Terminal 3:
cd "c:\Users\utkar\OneDrive\Desktop\website 2\landing eng\my-landing"
npm run dev
```

**Expected output:**
```
  VITE v5.x.x  ready in xxx ms

  ➜  Local:   http://localhost:5174/
```

### Step 3.7: Verify Website Loaded
```
URL: http://localhost:5174
Action: Wait for page to fully load
Expected: No errors in console
```

### Step 3.8: Check for Your Change
```
Look for hero section heading
Should display: "🧪 TEST HEADING - Updated"

If YES: ✓ SYNC WORKING!
If NO: Go to Step 3.9
```

### Step 3.9: Debug (If Not Showing)
```powershell
# Hard refresh the page:
Ctrl + F5

# Open DevTools:
F12 → Console tab

# Check for errors:
# Should see "Sections loaded from admin backend"
# No red error messages
```

---

## Test 4: Multiple Changes ✓

### Repeat Test 3 with Different Fields

1. Change "Page Subheading"
   - Save in admin
   - Refresh website
   - Verify it appears

2. Change "Live Text"
   - Save in admin
   - Refresh website
   - Verify "LIVE TODAY" banner updates

3. Upload new "Header Image URL"
   - Paste image URL
   - Save in admin
   - Refresh website
   - Verify image appears

---

## Test 5: Verify Data in MongoDB ✓

### Using MongoDB Compass (if installed)

```
1. Open MongoDB Compass
2. Connect to: mongodb://localhost:27017
3. Database: landing-admin
4. Collection: sections
5. Find document with key: "header"
6. Check extraData has your test changes
```

### Via Terminal

```powershell
# Connect to MongoDB CLI (if installed)
mongosh

# Run these commands:
use landing-admin
db.sections.findOne({key: "header"})

# Should show your saved data
```

---

## Test 6: Performance Check ✓

### Measure Sync Speed

```
1. Note the time when you click "Save Header"
2. Note the time when change appears on website
3. Calculate difference

Expected: 0.5 - 2 seconds
Acceptable: up to 5 seconds
Slow: > 5 seconds (check network)
```

---

## Verification Checklist

### ✅ Must Have

- [ ] Backend responds to `http://localhost:5000`
- [ ] Admin panel loads at `http://localhost:5173`
- [ ] Header API returns JSON: `http://localhost:5000/api/sections/header`
- [ ] Change in admin → Message "Header saved" appears
- [ ] Website fetches from backend without CORS errors
- [ ] New content appears on website after page refresh

### ⏳ Good to Have

- [ ] Sync happens within 2 seconds
- [ ] MongoDB data persists across page reloads
- [ ] Multiple changes work correctly
- [ ] No console errors in DevTools

---

## Success Indicators

### You Know It's Working When:

1. ✅ Admin panel shows "✅ Header saved"
2. ✅ No red errors in browser console
3. ✅ Website shows the new content after refresh
4. ✅ MongoDB has the updated document
5. ✅ Second change also syncs correctly

### Common Success Messages:

```
Backend logs:
  Server running on port 5000
  MongoDB Connected: 127.0.0.1
  PUT /api/sections/header 200

Admin panel:
  ✅ Header saved.

Website console:
  Sections loaded from admin backend

Browser network tab:
  GET http://localhost:5000/api/sections 200
```

---

## Troubleshooting Decision Tree

### Issue: "Header saved" doesn't appear

```
├─ Yes, but no message
│  └─ Backend working but response slow
│  └─ Solution: Check network tab, wait longer
│
└─ No, error message appears
   ├─ "Cannot reach server"
   │  └─ Backend not running
   │  └─ Solution: Start backend in Terminal 1
   │
   └─ "Unauthorized"
      └─ Not logged in
      └─ Solution: Login to admin panel
```

### Issue: Website shows old content

```
├─ Hard refresh doesn't help (Ctrl+F5)
│  └─ Browser cache issue
│  └─ Solution: Clear cache (Ctrl+Shift+Delete)
│
├─ Console shows network error
│  └─ Can't reach backend
│  └─ Solution: Check .env has correct API URL
│
└─ Console shows no errors
   └─ Data fetch succeeded but displaying default
   └─ Solution: Check LandingPage.jsx state update logic
```

### Issue: CORS error in console

```
└─ "Access-Control-Allow-Origin"
   └─ Backend CORS not enabled
   └─ Solution: Check server.js has app.use(cors())
   └─ Note: Already enabled, shouldn't happen
```

---

## Advanced Testing

### Test API Directly (Postman/Insomnia)

**GET Request:**
```
URL: http://localhost:5000/api/sections/header
Method: GET
Expected Response: 200 JSON
```

**PUT Request (if logged in):**
```
URL: http://localhost:5000/api/sections/header
Method: PUT
Headers: 
  Content-Type: application/json
  Authorization: Bearer <token>
Body:
{
  "title": "Test",
  "extraData": {
    "pageHeading": "Test Heading"
  }
}
Expected: 200 JSON
```

---

## Test Results Template

```
═══════════════════════════════════════
  HEADER SYNC TEST RESULTS
═══════════════════════════════════════

Date: _______________
Tester: _______________

CONNECTIVITY:
  Backend: ✓ ✗  (http://localhost:5000)
  Admin Panel: ✓ ✗  (http://localhost:5173)
  MongoDB: ✓ ✗

API TESTS:
  Fetch header: ✓ ✗
  Save header: ✓ ✗
  Website fetch: ✓ ✗

SYNC TEST:
  Admin changes appear: ✓ ✗
  Time to sync: _____ seconds
  Multiple changes: ✓ ✗

VERIFICATION:
  MongoDB data persists: ✓ ✗
  Console errors: None / Minor / Major
  Network errors: None / Minor / Major

NOTES:
_________________________________
_________________________________

═══════════════════════════════════════
```

---

## Final Verification

When all tests pass:

```
✅ HEADER SYNC IS WORKING CORRECTLY
✅ READY FOR PRODUCTION
✅ ALL SYSTEMS GO
```

You're ready to use the live sync! 🎉

---

**Last Updated:** December 23, 2025
**Test Version:** 1.0
