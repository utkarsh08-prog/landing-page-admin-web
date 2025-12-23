# Quick Start - Header Sync (5 Min Setup)

## What You Just Got ✅
- Admin panel header changes → Auto-sync to main website
- Real-time data binding via MongoDB
- No manual updates needed

---

## Quick Test (2 minutes)

### 1. Admin Panel: Make a Change
```
URL: http://localhost:5173
Tab: "Upper Section" or "Header"
Change: "Page Heading" field
Click: "Save Header" button
```

### 2. Main Website: Verify Sync
```
URL: http://localhost:5174 (or wherever it's running)
Refresh: Ctrl+F5 (hard refresh)
Check: Hero heading should show your new text
```

---

## Files Changed

✅ **Created:** `/landing eng/my-landing/src/api/sectionApi.js`
- API client to fetch sections from admin backend

✅ **Created:** `/landing eng/my-landing/.env`
- Config: `VITE_ADMIN_API_URL=http://localhost:5000`

✅ **Already Connected:** `LandingPage.jsx`
- Already fetches and displays header data
- No changes needed!

---

## Services Status

| Service | Port | Status |
|---------|------|--------|
| Backend | 5000 | ✅ Running |
| Admin Panel | 5173 | ✅ Running |
| Main Website | 5174+ | ✅ Ready |

---

## How It Works (Simple Version)

```
Admin Panel               Backend              Main Website
    ↓                       ↓                      ↓
User edits            Saves to MongoDB       Fetches on load
"Save Header"  →      key: "header"     →    Updates display
```

---

## Common Fields

When you edit in admin panel → Appears on main website:

- **Page Heading** → Hero main title
- **Page Subheading** → Hero subtitle
- **Main Heading** → Hero heading (alternative)
- **Live Text** → "LIVE TODAY" banner
- **Header Image** → Header section image

---

## API Endpoints

```
GET  http://localhost:5000/api/sections           (fetch all)
GET  http://localhost:5000/api/sections/:key      (fetch one)
PUT  http://localhost:5000/api/sections/:key      (admin only - save)
```

---

## Troubleshooting

**Changes not showing?**
1. Hard refresh: `Ctrl+F5`
2. Clear cache: `Ctrl+Shift+Delete`
3. Check backend running: `http://localhost:5000`

**Getting CORS error?**
- Backend has CORS enabled
- Check `.env` has correct URL

---

## Next Actions

1. ✅ **Test:** Edit header in admin → Verify on website
2. ⏳ **Expand:** Apply same pattern to other sections (hero, pricing, etc.)
3. 🚀 **Deploy:** Move to production with environment variables

---

**Ready to test?** Go to admin panel and make a change! 🎯

Full guide: See `HEADER_CONNECTION_GUIDE.md`
