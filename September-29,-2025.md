# Knitting App Project - Things To Do (with Definition of Done)

## Phase 1: Backend Foundation
- [ ] Scaffold .NET FastEndpoints backend with Okta authentication ☐ DoD: Backend project runs and returns 200 on `/health`
- [ ] Implement health check (`/health`) and current user endpoint (`/me`) ☐ DoD: Both endpoints return correct JSON
- [ ] Add error handling + logging middleware ☐ DoD: Errors return structured JSON and logs appear in console

## Phase 2: Ravelry API Integration
- [ ] Create typed Ravelry API client in backend ☐ DoD: Can call Ravelry test endpoint successfully
- [ ] Implement `GET /patterns/search` endpoint (cache-first, fetch on miss) ☐ DoD: Returns at least 10 patterns when searching
- [ ] Implement `GET /patterns/{id}` endpoint (returns cached detail, refresh if stale) ☐ DoD: Returns correct detail for known Ravelry ID
- [ ] Store thin cache in SQL Server table `PatternsLite` ☐ DoD: Records appear in SQL when fetching new patterns

## Phase 3: Inventory Management
- [ ] Create SQL tables for `Needles`, `Yarn`, `Users`, `Favorites` ☐ DoD: Schema migrated and visible in SSMS
- [ ] Implement CRUD endpoints for needles (`/inventory/needles`) ☐ DoD: Can add, update, delete, and list needles via API
- [ ] Implement CRUD endpoints for yarn (`/inventory/yarn`) ☐ DoD: Can add, update, delete, and list yarns via API
- [ ] Implement favorites endpoint (`POST /users/{id}/favorites`) ☐ DoD: User can save/remove favorites and data persists

## Phase 4: Mobile App (React Native + Expo)
- [ ] Set up new React Native Expo app ☐ DoD: App runs in Expo Go on iOS simulator/device
- [ ] Add authentication flow (Okta → backend → Ravelry proxy) ☐ DoD: User can log in and see “Welcome” message from backend
- [ ] Build search screen hitting `/patterns/search` ☐ DoD: Search results render list of patterns with images
- [ ] Build detail screen hitting `/patterns/{id}` ☐ DoD: Tapping result shows cached detail in app
- [ ] Add SQLite persistence for offline (PatternsLite + Needles) ☐ DoD: Data visible offline in airplane mode
- [ ] Build needle inventory screen with CRUD against backend ☐ DoD: Add/update/remove needle and sync with backend

## Phase 5: AI Inspiration Feature
- [ ] Add `Inspiration` table in SQL Server ☐ DoD: Schema migrated and visible in SSMS
- [ ] Build Python FastAPI microservice for GPT-2/DistilGPT-2 inference ☐ DoD: `/generate` endpoint returns sample text
- [ ] Add nightly job to embed pattern metadata (title + tags) ☐ DoD: Vectors stored for at least 100 patterns
- [ ] Implement `/ai/inspiration` endpoint ☐ DoD: Returns generated inspiration text given user inventory
- [ ] Integrate daily inspiration screen in mobile app ☐ DoD: User sees new suggestion each day

## Phase 6: Maintenance & Enhancements
- [ ] Add background job for refreshing stale Ravelry cache ☐ DoD: Cached records auto-refresh after 30 days
- [ ] Add metrics: cache hit ratio, latency, API usage ☐ DoD: Metrics visible in logs or dashboard
- [ ] Improve filters & sorting in search ☐ DoD: User can filter by craft, needle size, or yarn weight
- [ ] Expand inventory to include yarn stash, projects, notes ☐ DoD: New fields supported in API + app

---

✅ **Reminder**: Keep Ravelry data thin (cache only what’s needed).  
✅ **All Ravelry calls must go through your backend** (never direct from app).  
✅ **Offline first UX**: cache minimal rows in SQLite.  
