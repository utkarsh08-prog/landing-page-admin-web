# Upper Section Header Connection Guide

## Overview
The **upper section (header)** from the admin panel is now fully connected to the main website. When you make changes in the admin panel, they automatically sync to the live website.

---

## Architecture

### Backend (Admin API)
- **URL:** `http://localhost:5000`
- **Port:** 5000
- **Database:** MongoDB (local)
- **Routes:**
  - `GET /api/sections/:key` - Fetch section by key (public)
  - `PUT /api/sections/:key` - Update section (admin only)
  - `GET /api/hero` - Get hero section

### Frontend (Admin Panel)
- **URL:** `http://localhost:5173`
- **Port:** 5173
- **Technology:** React + Vite

### Main Website
- **Location:** `landing eng/my-landing`
- **Port:** (setup when you run `npm run dev`)
- **Fetches from:** Admin Backend API

---

## How It Works

### 1. Admin Panel Flow
When you edit the header/upper section in the admin panel:
1. User edits fields in `DashboardPage.jsx`
2. Clicks "Save Header"
3. `handleSaveHeader()` sends data via `updateSection(SECTION_KEY_HEADER, payload)`
4. API call: `PUT http://localhost:5000/api/sections/header`
5. Backend saves to MongoDB under key: `header`

### 2. Main Website Flow
When the main website loads:
1. `LandingPage.jsx` mounts
2. Makes request to: `GET http://localhost:5000/api/sections`
3. Loops through sections and finds `key: "header"`
4. Extracts data from `extraData` object:
   - `mainHeading` → Hero heading
   - `pageSubheading` or `subText` → Hero subline
5. Updates state and re-renders with new content

### 3. Data Structure
Header section stored in MongoDB:
```json
{
  "key": "header",
  "title": "Transform Your Business...",
  "subtitle": "Get clarity, strategy...",
  "imageUrl": "https://...",
  "extraData": {
    "pageHeading": "Transform Your Business With Personal 1-on-1 Guidance",
    "pageSubheading": "Get clarity, strategy & direction tailored exactly for YOUR business.",
    "liveText": "LIVE TODAY",
    "mainHeading": "Transform Your Business...",
    "subText": "Get clarity, strategy & direction..."
  }
}
```

---

## Setup & Configuration

### Step 1: Environment Variables

**Main Website (.env)**
```
# Admin Backend API
VITE_ADMIN_API_URL=http://localhost:5000
VITE_ADMIN_API_KEY=
```

**Admin Panel (.env)** - (already configured)
```
MONGODB_URI=mongodb://localhost:27017/landing-admin
JWT_SECRET=your-secret-key
PORT=5000
```

### Step 2: Start Services

**Terminal 1 - Backend**
```powershell
cd "c:\Users\utkar\OneDrive\Desktop\website 2\admin panel\landing-admin\backend"
npm run dev
# Output: Server running on port 5000
```

**Terminal 2 - Admin Panel**
```powershell
cd "c:\Users\utkar\OneDrive\Desktop\website 2\admin panel\landing-admin\frontend"
npm run dev
# Output: ➜ Local: http://localhost:5173/
```

**Terminal 3 - Main Website**
```powershell
cd "c:\Users\utkar\OneDrive\Desktop\website 2\landing eng\my-landing"
npm run dev
# Output: ➜ Local: http://localhost:5174/
```

---

## Testing the Connection

### Test 1: Verify Backend is Running
```powershell
# In PowerShell
(curl http://localhost:5000).content
# Should return: API is running...
```

### Test 2: Fetch Header Data
```powershell
# Fetch header section
$response = Invoke-WebRequest -Uri "http://localhost:5000/api/sections/header" -UseBasicParsing
$response.Content | ConvertFrom-Json | ConvertTo-Json
```

### Test 3: Live Change Test
1. Go to Admin Panel: `http://localhost:5173`
2. Navigate to "Upper Section" / "Header" tab
3. Change the main heading to: `"TEST HEADING - Updated"`
4. Click "Save Header"
5. Go to Main Website: `http://localhost:5174` (or wherever it's running)
6. Refresh the page
7. **Expected:** The new heading appears in the hero section

### Test 4: Browser Console Check
Open DevTools in main website (F12 → Console):
```javascript
// Should see logs of fetched sections
console.log("Sections loaded from admin backend")
```

---

## File Locations

### Admin Panel Header Code
- **Component:** [admin panel/landing-admin/frontend/src/pages/DashboardPage.jsx](../admin%20panel/landing-admin/frontend/src/pages/DashboardPage.jsx#L96)
  - State: `form` (headerImageUrl, pageHeading, pageSubheading, etc.)
  - Save function: `handleSaveHeader()` (line 841)
  - Payload structure (lines 843-857)

### Main Website Integration
- **File:** [landing eng/my-landing/src/LandingPage.jsx](../../landing%20eng/my-landing/src/LandingPage.jsx)
  - Fetch logic: Line ~1763+
  - State updates: `setHeroHeading()`, `setHeroSubline()`
  - Uses data from: `header.extraData`

### API Client
- **Admin Panel:** [admin panel/landing-admin/frontend/src/api/sectionApi.js](../admin%20panel/landing-admin/frontend/src/api/sectionApi.js)
- **Main Website:** [landing eng/my-landing/src/api/sectionApi.js](../../landing%20eng/my-landing/src/api/sectionApi.js)

### Backend Routes
- **File:** [admin panel/landing-admin/backend/src/routes/sectionRoutes.js](../admin%20panel/landing-admin/backend/src/routes/sectionRoutes.js)
- **Model:** [admin panel/landing-admin/backend/src/models/Section.js](../admin%20panel/landing-admin/backend/src/models/Section.js)

---

## Key Fields to Sync

| Admin Field | Database Key | Main Website Usage |
|---|---|---|
| Page Heading | `extraData.pageHeading` | Hero main heading |
| Page Subheading | `extraData.pageSubheading` | Hero subline (primary) |
| Sub Text | `extraData.subText` | Hero subline (fallback) |
| Header Image | `imageUrl` | Header image (if used) |
| Live Text | `extraData.liveText` | "LIVE TODAY" banner |
| Main Heading | `extraData.mainHeading` | Hero main heading |

---

## Troubleshooting

### Issue: Website shows default text instead of synced content
**Solution:**
1. Check backend is running: `http://localhost:5000` should show "API is running..."
2. Check .env file has `VITE_ADMIN_API_URL=http://localhost:5000`
3. Open browser DevTools → Network tab
4. Reload page and look for GET request to `http://localhost:5000/api/sections`
5. Verify response contains `key: "header"`

### Issue: Changes don't appear after saving
**Solution:**
1. Clear browser cache (Ctrl+Shift+Delete)
2. Force refresh (Ctrl+F5)
3. Check MongoDB is running locally
4. Verify backend logs show no errors

### Issue: CORS errors
**Solution:**
Backend already has CORS enabled. If still issues:
- Check backend `server.js` has `app.use(cors())`
- Verify correct API URL in .env

---

## API Response Example

When main website fetches header:
```json
{
  "_id": "65a1b2c3d4e5f6g7h8i9j0k",
  "key": "header",
  "title": "Transform Your Business With Personal 1-on-1 Guidance",
  "subtitle": "Get clarity, strategy & direction...",
  "content": "Get clarity, strategy & direction...",
  "imageUrl": "https://example.com/header.jpg",
  "extraData": {
    "pageHeading": "Transform Your Business With Personal 1-on-1 Guidance",
    "pageSubheading": "Get clarity, strategy & direction tailored exactly for YOUR business.",
    "liveText": "LIVE TODAY",
    "mainHeading": "Transform Your Business With Personal 1-on-1 Guidance",
    "subText": "Get clarity, strategy & direction tailored exactly for YOUR business."
  },
  "createdAt": "2024-12-23T10:00:00Z",
  "updatedAt": "2024-12-23T10:15:00Z"
}
```

---

## Next Steps

1. **Test Live Sync:**
   - Make a change in admin panel upper section
   - Save it
   - Refresh main website
   - Verify the change appears

2. **Production Setup:**
   - Deploy backend to hosted server
   - Update `VITE_ADMIN_API_URL` to production backend URL
   - Add API key authentication if needed

3. **Additional Sections:**
   - Same pattern can be applied to hero, pricing, FAQ, etc.
   - Each section uses its own `key` in the database
   - Add sections using the same `getSectionByKey()` pattern

---

## Support

For issues or questions:
1. Check the backend logs (Terminal 1)
2. Check the browser console (DevTools F12)
3. Check the network tab for failed requests
4. Verify MongoDB is running locally: `mongod`

---

**Status:** ✅ Connected and Ready to Sync
**Last Updated:** December 23, 2025
