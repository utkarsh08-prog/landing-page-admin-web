# Data Flow Diagram & Architecture

## End-to-End Flow

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         ADMIN PANEL (React)                             │
│  DashboardPage.jsx - Header/Upper Section Tab                          │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  User Edits Form:                                                      │
│  ├─ Page Heading: "Transform Your Business..."                        │
│  ├─ Page Subheading: "Get clarity, strategy..."                       │
│  ├─ Live Text: "LIVE TODAY"                                           │
│  ├─ Header Image URL: "https://..."                                   │
│  └─ [SAVE HEADER BUTTON]                                              │
│                                                                         │
└────────┬──────────────────────────────────────────────────────────────┘
         │ handleSaveHeader()
         │ ↓
         │ updateSection("header", payload)
         │ ↓
    ┌────────────────────────────────────────────┐
    │ API Client: sectionApi.js                 │
    │ apiClient.put("/api/sections/header", ...) │
    └────────┬───────────────────────────────────┘
             │ HTTP PUT Request
             │ ↓
┌────────────────────────────────────────────────────────────────────────┐
│                       BACKEND API (Node.js/Express)                    │
│                    server.js:5000                                      │
├────────────────────────────────────────────────────────────────────────┤
│                                                                        │
│  Route: PUT /api/sections/header                                      │
│  ├─ Middleware: protect (Auth check)                                  │
│  ├─ Find or Create Section with key: "header"                         │
│  ├─ Update fields: title, subtitle, imageUrl, extraData              │
│  └─ Save to MongoDB                                                   │
│                                                                        │
└────────┬────────────────────────────────────────────────────────────┘
         │ MongoDB Save
         │ ↓
    ┌──────────────────────────────────────┐
    │      MongoDB Database                │
    │  Collection: sections                │
    │  ├─ key: "header"                    │
    │  ├─ title: "Transform..."            │
    │  ├─ imageUrl: "https://..."          │
    │  └─ extraData: {                      │
    │     ├─ pageHeading: "Transform..."   │
    │     ├─ mainHeading: "Transform..."   │
    │     └─ subText: "Get clarity..."     │
    │     }                                 │
    └────────┬─────────────────────────────┘
             │ (Data persisted)
             │ ↓ (Main website fetches)
    ┌────────────────────────────────────────┐
    │ GET /api/sections (from main website) │
    └────────┬───────────────────────────────┘
             │ HTTP GET Request
             │ ↓
┌─────────────────────────────────────────────────────────────────────────┐
│               MAIN WEBSITE (React/Vite)                                │
│               LandingPage.jsx                                           │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  1. Component Mounts → useEffect()                                     │
│  2. Fetch from Backend:                                                │
│     fetch("http://localhost:5000/api/sections")                       │
│  3. Find section with key: "header"                                    │
│  4. Extract data:                                                      │
│     ├─ header.extraData.mainHeading → setHeroHeading()               │
│     ├─ header.extraData.pageSubheading → setHeroSubline()            │
│     └─ header.imageUrl → display image                                │
│  5. State Updated → Component Re-renders                               │
│  6. Hero Section Displays New Content:                                 │
│     ├─ Heading: "Transform Your Business..."                          │
│     ├─ Subline: "Get clarity, strategy..."                            │
│     └─ Image: [Header image]                                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## State Flow Diagram

```
ADMIN PANEL STATE:
┌─────────────────────────────────┐
│ form = {                        │
│   pageHeading: "",              │
│   pageSubheading: "",           │
│   liveText: "",                 │
│   mainHeading: "",              │
│   subText: "",                  │
│   headerImageUrl: ""            │
│ }                               │
└─────────────────────────────────┘
          ↓ (User types)
┌─────────────────────────────────┐
│ form = {                        │
│   pageHeading: "Transform...",  │
│   pageSubheading: "Get...",     │
│   ...                           │
│ }                               │
└─────────────────────────────────┘
          ↓ (Click Save)
  SEND TO BACKEND ────→ MONGODB
          ↓
┌─────────────────────────────────┐
│ Payload = {                     │
│   title: "Transform...",        │
│   subtitle: "Get...",           │
│   imageUrl: "...",              │
│   extraData: {                  │
│     pageHeading: "Transform...",│
│     pageSubheading: "Get...",   │
│     mainHeading: "Transform...",│
│     subText: "Get..."           │
│   }                             │
│ }                               │
└─────────────────────────────────┘
```

---

## MongoDB Document Structure

```json
{
  "_id": ObjectId("65a1b2c3d4e5f6g7h8i9j0k"),
  "key": "header",
  "title": "Transform Your Business With Personal 1-on-1 Guidance",
  "subtitle": "Get clarity, strategy & direction tailored exactly for YOUR business.",
  "content": "Get clarity, strategy & direction tailored exactly for YOUR business.",
  "imageUrl": "https://example.com/header-image.jpg",
  "extraData": {
    "pageHeading": "Transform Your Business With Personal 1-on-1 Guidance",
    "pageSubheading": "Get clarity, strategy & direction tailored exactly for YOUR business.",
    "liveText": "LIVE TODAY",
    "mainHeading": "Transform Your Business With Personal 1-on-1 Guidance",
    "subText": "Get clarity, strategy & direction tailored exactly for YOUR business."
  },
  "createdAt": ISODate("2024-12-23T10:00:00.000Z"),
  "updatedAt": ISODate("2024-12-23T10:15:00.000Z"),
  "__v": 0
}
```

---

## File Dependencies

```
Admin Panel                          Backend                         Main Website
─────────────────────────────────────────────────────────────────────────────────

DashboardPage.jsx                    server.js                       LandingPage.jsx
    ↓                                    ↓                               ↓
sectionApi.js ←──────────────────→ sectionRoutes.js ←────────────→ sectionApi.js
    ↓                                    ↓                               ↓
apiClient.js                         Section.js (Model)             .env config
    ↓                                    ↓
axios/fetch                          MongoDB
```

---

## API Contract

### Request (Admin Panel → Backend)

```
PUT http://localhost:5000/api/sections/header

Headers:
- Content-Type: application/json
- Authorization: Bearer <jwt-token>

Body:
{
  "title": "Transform Your Business...",
  "subtitle": "Get clarity, strategy...",
  "content": "Get clarity, strategy...",
  "imageUrl": "https://...",
  "extraData": {
    "pageHeading": "Transform Your Business...",
    "pageSubheading": "Get clarity, strategy...",
    "liveText": "LIVE TODAY",
    "mainHeading": "Transform Your Business...",
    "subText": "Get clarity, strategy..."
  }
}
```

### Response (Backend → MongoDB)

```json
{
  "_id": "65a1b2c3d4e5f6g7h8i9j0k",
  "key": "header",
  "title": "Transform Your Business...",
  "subtitle": "Get clarity, strategy...",
  "content": "Get clarity, strategy...",
  "imageUrl": "https://...",
  "extraData": { ... },
  "createdAt": "2024-12-23T10:00:00Z",
  "updatedAt": "2024-12-23T10:15:00Z",
  "success": true
}
```

### Request (Main Website → Backend)

```
GET http://localhost:5000/api/sections

Headers:
- Content-Type: application/json

Query Params: (none, fetches all)
```

### Response (Backend → Main Website)

```json
[
  {
    "_id": "65a1b2c3d4e5f6g7h8i9j0k",
    "key": "header",
    "title": "Transform Your Business...",
    "subtitle": "Get clarity, strategy...",
    "imageUrl": "https://...",
    "extraData": { ... },
    "createdAt": "2024-12-23T10:00:00Z",
    "updatedAt": "2024-12-23T10:15:00Z"
  },
  {
    "key": "hero",
    ...
  },
  ...more sections
]
```

---

## Timing Diagram

```
Time:     Admin User          Admin API       Database       Website User
────────────────────────────────────────────────────────────────────────────

  T=0:    Opens Header Tab
          
  T=1:    Types new heading
          
  T=2:    Clicks "Save"
                  │
                  ├──────→ PUT /api/sections/header
                  │
  T=3:                    Validates & Saves to MongoDB
                          │
                          └─→ ✓ Saved
                  │
  T=4:    ✓ "Header saved" message
  
  T=5:                                                      Page loads
                                                            │
                                                            ├→ GET /api/sections
                                                            │
  T=6:                                        Fetches from MongoDB
                                              │
                                              └→ Returns section data
                                                            │
  T=7:                                                      Processes response
                                                            │
                                                            └→ Updates state
                                                            │
  T=8:                                                      Re-renders
                                                            │
  T=9:                                                      ✓ New heading visible!
```

---

## Error Handling Flow

```
User saves in Admin
        │
        ├─→ API Error (e.g., 500)
        │   └─→ Backend logs error
        │   └─→ API returns error message
        │   └─→ Admin panel shows: "❌ Error saving header"
        │   └─→ Data NOT saved to database
        │   └─→ Website still shows old content
        │
        ├─→ Network Error
        │   └─→ Browser can't reach backend
        │   └─→ Admin console shows: Network error
        │   └─→ Data NOT saved
        │
        └─→ Success (200)
            └─→ Backend saves to MongoDB
            └─→ Admin shows: "✅ Header saved"
            └─→ Website will fetch new data on next page load
```

---

## Key Technologies

| Layer | Technology | Port | Purpose |
|-------|-----------|------|---------|
| Admin Frontend | React + Vite | 5173 | UI for editing |
| Admin Backend | Express.js | 5000 | REST API |
| Database | MongoDB | 27017 | Data persistence |
| Main Website | React + Vite | 5174+ | Display synced content |
| HTTP | REST API | N/A | Communication |

---

## Environment Variables

```
ADMIN PANEL (.env):
- None required for this flow (uses localhost:3000)

BACKEND (.env):
- MONGODB_URI=mongodb://localhost:27017/landing-admin
- JWT_SECRET=your-secret-key
- PORT=5000

MAIN WEBSITE (.env):
- VITE_ADMIN_API_URL=http://localhost:5000
- VITE_ADMIN_API_KEY=(optional)
```

---

## Summary

1. **Admin makes change** → Saves to backend
2. **Backend validates & saves** → Stores in MongoDB
3. **Website fetches data** → On page load
4. **Website displays** → User sees new content

**Result:** One source of truth (MongoDB) synced across all platforms! 🎯
